# clickhouse-blood

Native ClickHouse driver for the [Blood](https://blood-lang.org) language.

The library speaks both ClickHouse protocols:

- native TCP on port `9000`
- HTTP on port `8123`

It is implemented in Blood. It does not wrap the Go, C++, or Rust drivers.

## Status

Ping, buffered and streaming queries, SQL exec, binary INSERT (including Map, LowCardinality, Nullable, Decimal128, and Array(JSON)), nested types, compression, pooling, and query timeouts work against a local ClickHouse.

HTTP sessions use `Client.start_session`. Optional TLS/HTTPS is available with `Options.with_tls`. Blood cryptography and TLS are **unaudited**. Treat secure connections as unaudited transport, not production-certified TLS.

Blood itself is early pre-alpha.

## Requirements

- Blood 0.0.28
- A ClickHouse server. Tests use a local Docker instance only.

```sh
docker run -d --name clickhouse-blood-test \
  -p 8123:8123 -p 9000:9000 \
  -e CLICKHOUSE_PASSWORD=clickhouse \
  clickhouse/clickhouse-server:latest
```

HTTPS and native TLS tests also expect a local TLS ClickHouse on `8443` and `9440`, using the CA in `testdata/tls/ca.crt`. To use the CA that signed your local server certificate, run `CLICKHOUSE_BLOOD_TEST_CA_FILE=/path/to/ca.crt blood test`. This test-only override keeps hostname verification enabled for `localhost`.

Chunked native tests expect a local ClickHouse with `proto_caps` set to `chunked` on `19000`, plus a TLS instance on `19440`. The default ClickHouse `proto_caps` is `notchunked`.

The stalled-handshake and health-check tests open their own loopback listeners on ephemeral ports.

## Usage

```blood
provide { std.sys.Net.Live, std.sys.Dns.Live, std.sys.Clock.Live, std.sys.Random.Live, std.sys.SystemFs } {
    let client = clickhouse_blood.connect(clickhouse_blood.Options.local_native())?
    defer client.close()
    client.ping()?
    let result = client.query("SELECT 1")?
    let _ = result
}
```

Use `Options.local_http()` for the HTTP interface. Set `Options.compression` to enable native LZ4 frames or HTTP `compress=1`. Call `Client.start_session` before HTTP temporary tables or other session state. Use `Client.query_with` and `Client.exec_with` for `{name:Type}` query parameters. Use `Options.with_hosts` to try ClickHouse hosts in order when a connection fails.

Default local test credentials: user `default`, password `clickhouse`.

## Streaming query results

Use `Client.stream(sql)` or `Client.stream_with(sql, params)` on either protocol to process one block at a time. The callback borrows each nonempty data block in order. Clone only values you need to keep. The driver retains the current block and transport buffers. The server's block size, the largest value and compression frames affect peak memory.

This example uses the connected `client` from above.

```blood
let rows: u64 = 0
let sum: u64 = 0
let sql = "SELECT number FROM numbers({n:UInt64}) SETTINGS max_block_size=8192"
let progress = client.stream_with(sql, [clickhouse_blood.QueryParam.literal("n", "1000000")]) { block =>
    rows += block.rows
    for value in block.columns[0].values {
        sum += value.as_u64()?
    }
    .Continue
}?
```

Return a `StreamControl` value from the callback.

- `.Continue` requests another block.
- `.Stop` stops callbacks and reads the remaining response, including any late errors. This allows a healthy connection to be reused. Draining a long query can take time and uses the same query timeout.
- `.Cancel` returns immediately and marks the connection unusable. Close it or release it to the pool promptly. This is local cancellation with no confirmation from the server.

Callback failures propagate to the caller and retire the connection. Results delivered before a later failure are partial. Check the final return before treating the query as successful. The returned `Progress` contains native server statistics and is zeroed for HTTP. Count delivered rows in the callback as shown above.

Use `Client.query` or `Client.query_with` when you need all blocks, including schema-only blocks, in one `QueryResult`.

## Settings, timeouts and connection reuse

Set `Options.settings` to a list of `Setting { name, value }` pairs for queries, SQL execution and binary inserts. HTTP percent-encodes these values in the request URL. The last occurrence of a setting wins. Use the dedicated options for credentials, database, sessions and compression. HTTP rejects reserved names and the `param_` prefix.

`Client.ping()` and HTTP `Client.check_session()` use `query_timeout_ms`. If this is zero, ordinary queries remain untimed and health checks use `connect_timeout_ms` (5 seconds if both are zero). A timeout or incomplete HTTP response invalidates the connection. If a column type is unsupported, HTTP drains the remaining body for reuse. Native TCP retires the connection.

`Pool.acquire()` pings idle clients before reuse. `Pool.release()` closes broken, foreign and session-bound clients. For native connections, a simple single SELECT can reuse the connection. Other SQL, including SET and temporary-table creation, conservatively retires it on release. Keep the same client for the full lifetime of a temporary table.

For HTTP, call `start_session()` after acquiring a client. The pool rejects a fixed session ID at checkout to prevent separate borrowers from sharing server state. Use `connect` directly when a fixed ID is required.

## Binary inserts and values

`Client.insert(table, block)` encodes the complete block before sending the request. Each column must contain exactly `block.rows` values. A local encoding error leaves the connection usable. If a transport error occurs after submission, check whether the rows were stored before retrying.

- Use `Value.UInt` for unsigned integers and `Value.Int` for signed integers. Values must fit the declared width. For `Bool`, use `Value.Bool` or a `Value.UInt` of 0 or 1.
- Use `Nullable(T)` for missing values. A null in a plain numeric column is rejected.
- For `Decimal(P, S)`, supply unscaled integer digits and the exact scale. For example, `.Decimal { unscaled: "-1230", scale: 2 }` represents -12.30. The driver rejects excess digits and mismatched scales. Server precision limits vary by version.
- A ClickHouse `String` accepts `Value.Str` or `Value.Bytes`. Reads return `Str` for valid UTF-8 and `Bytes` otherwise, including inside arrays and dictionaries. Use `Bytes` of the exact width for `FixedString(N)`, UUID and IPv6.

## Protocols

Native TCP uses the ClickHouse handshake, Ping/Pong, and Native blocks. This version advertises protocol revision 54502, including chunked packet framing and String offsets.

HTTP sends `X-ClickHouse-User` and `X-ClickHouse-Key`, pings `/ping`, and reads Native query results through `default_format=Native`.

Binary INSERT uses `INSERT INTO table FORMAT Native` and Native blocks.

## Tests

```sh
blood check
blood test
blood test --tag soak
BLOOD_NO_VERDICT_CACHE=1 blood test --release --tag bench --show-output
```

Integration tests expect ClickHouse on `127.0.0.1`. Do not point them at a remote server.

Soak tests repeat native and HTTP queries, recover from query errors, and reuse a connection pool. The benchmark tag reports repeated `SELECT 1` timings and isolates tuple decoding, dictionary encoding and fixed-width reads. The codec benchmark prepares its input and checks the output outside the timed intervals. Timings are in nanoseconds.

Streaming tests use loopback peers that withhold the end of a response until the first callback. Large-transfer tests check each tuple and nullable dictionary label after inserting 20,000 rows through TCP, HTTP, TLS and chunked native connections.

## License

MIT
