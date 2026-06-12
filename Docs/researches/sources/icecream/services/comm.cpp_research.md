# Research: sources/icecream/services/comm.cpp

## Purpose
`comm.cpp` is the transport and protocol implementation for Icecream service-to-service communication. It owns socket setup, protocol version negotiation, framed message parsing, compression, scheduler broadcast discovery, and concrete serialization logic for the message classes declared in `comm.h`.

## Important APIs/Data Structures
- `MsgChannel` implements nonblocking socket I/O, buffered framing, protocol handshake, and typed message send/receive.
- `Service::createChannel()` opens TCP or Unix-domain connections and wraps them in a negotiated `MsgChannel`.
- `Broadcasts` sends scheduler version beacons and parses them back.
- `DiscoverSched` broadcasts for schedulers, ranks replies by protocol version and start time, and converts the winning endpoint into a `MsgChannel`.
- Message serializers such as `GetCSMsg`, `CompileFileMsg`, `FileChunkMsg`, `JobDoneMsg`, and `LoginMsg` encode protocol-version-dependent payloads.

## Control Flow
- A new channel starts in `NEED_PROTO`, exchanges protocol integers, and transitions to `NEED_LEN`.
- `read_a_bit()` fills `inbuf`, then `update_state()` advances through `NEED_LEN`, `FILL_BUF`, and `HAS_MSG`.
- `get_msg()` reads the type tag, constructs the matching message subclass, calls `fill_from_channel()`, validates full consumption, then resets the channel to `NEED_LEN`.
- `send_msg()` reserves a length prefix, lets the message serialize itself, patches in the encoded size, and flushes according to blocking/bulk flags.
- Scheduler discovery sends UDP broadcasts, collects compatible replies, picks the best scheduler, and then attempts a TCP connection.

## Dependencies
- POSIX sockets, `poll`, `fcntl`, `getnameinfo`, `gethostbyname`, and Unix-domain socket APIs.
- Compression libraries `lzo` and `zstd`.
- Capability checks through `libcap-ng` when available.
- Local helpers from `getifaddrs.h`, `logging.h`, `job.h`, and protocol constants from `comm.h`.

## Integration Points
- `CompileFileMsg` and related serializers depend on `CompileJob` layout from `job.h`.
- `Broadcasts` and `DiscoverSched` rely on `kde_getifaddrs()` to enumerate interfaces for UDP discovery.
- Logging hooks are pervasive for diagnostics, remote status propagation, and test-only environment variables such as `ICECC_TESTS` and `ICECC_TEST_SCHEDULER_PORTS`.
- Feature flags like `NODE_FEATURE_ENV_ZSTD` must stay synchronized with `supported_features_to_string()` in `util.cpp`.

## Risks
- Compatibility logic is dense: many message fields are gated by protocol versions 22, 28, 30, 31, 34, 35, 39, 40, 41, 42, 43, and 44.
- The code mixes transport, discovery, and per-message serialization in one large unit, which raises regression risk when changing any protocol detail.
- `gethostbyname()` and IPv4-only paths limit address-family support.
- Compression and framing paths treat malformed input as fatal, which is correct for safety but can make mixed-version debugging hard.

## Test/Build Signals
- No standalone tests are defined in this file, but it contains explicit test hooks via `ICECC_TESTS`, `ICECC_TEST_SCHEDULER_PORTS`, `ICECC_TEST_FLUSH_LOG_MARK`, and `ICECC_TEST_LOG_HEADER`.
- The existence of many narrow protocol-version branches suggests compatibility testing is important even though the listed test sources do not exercise it directly.
- Build requires socket headers plus `lzo` and `zstd` development support.
