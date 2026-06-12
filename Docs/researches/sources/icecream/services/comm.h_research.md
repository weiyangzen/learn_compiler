# Research: sources/icecream/services/comm.h

## Purpose
`comm.h` is the protocol contract for Icecream services. It defines protocol version bounds, message type IDs, transport abstractions, scheduler discovery helpers, feature flags, and every message payload class used across the wire.

## Important APIs/Data Structures
- `PROTOCOL_VERSION` and `MIN_PROTOCOL_VERSION` define forward/backward compatibility boundaries.
- `Msg` is the polymorphic base class with `fill_from_channel()` and `send_to_channel()`.
- `MsgChannel` exposes `get_msg()`, `send_msg()`, typed `<<` and `>>` operators, compression helpers, and protocol metadata.
- `Service`, `Broadcasts`, and `DiscoverSched` provide connection creation and UDP-based scheduler discovery.
- Message structs such as `GetCSMsg`, `UseCSMsg`, `CompileFileMsg`, `CompileResultMsg`, `LoginMsg`, and monitor-specific `Mon*` messages carry the protocol payloads.

## Control Flow
- Consumers negotiate the protocol through `MsgChannel`, then send and receive subclasses of `Msg`.
- Discovery is split between outbound scheduler broadcasts and inbound selection logic in `DiscoverSched`.
- Per-message control flow is serializer-driven: each subclass controls field ordering and optional fields based on `protocol`.

## Dependencies
- Network and socket headers from the C library.
- `job.h` for `CompileJob::Language`, `CompileJob`, and argument list usage.
- Standard containers such as `std::list`, `std::string`, and pairs for `Environments`.

## Integration Points
- Any daemon, scheduler, monitor, or client that speaks this protocol must include this header and match the field ordering implemented in `comm.cpp`.
- `util.cpp` consumes `NODE_FEATURE_ENV_XZ` and `NODE_FEATURE_ENV_ZSTD` when rendering feature flags.
- Scheduler and monitor components depend on `DiscoverSched`, `Broadcasts`, and the `Mon*` message types.

## Risks
- The header centralizes a large amount of ABI-like protocol state, so reordering fields or changing enums can silently break interoperability.
- Several message types encode backward-compatibility assumptions that are only obvious when paired with `comm.cpp`.
- The transport and payload concerns are tightly coupled, which makes incremental protocol evolution harder.

## Test/Build Signals
- The build signal is structural: every serializer in `comm.cpp` must remain aligned with these declarations.
- Versioned comments around protocol upgrades are a maintenance hint that compatibility tests are expected whenever `PROTOCOL_VERSION` changes.
- No direct test file includes this header in the listed subset, but many service-layer files depend on it transitively.
