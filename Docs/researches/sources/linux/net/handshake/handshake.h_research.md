# Research: sources/linux/net/handshake/handshake.h

## Purpose
Defines internal data structures and function prototypes for the generic handshake service.

## Important APIs/Data Structures
- `struct handshake_net` holds per-net pending request count, limit, request list, spinlock, and flags.
- `struct handshake_req` represents a single socket handshake, including list/rhashtable nodes, flags, protocol, socket pointer, original destructor, and flexible private area.
- `struct handshake_proto` describes a protocol handler class, private data size, flags, and `hp_accept`, `hp_done`, `hp_destroy` callbacks.
- Flag enums identify net draining, request completion/session state, and protocol notification behavior.

## Control Flow
The header has no implementation flow. It defines the contracts used by request lifecycle code, generic netlink dispatch, TLS adapter code, and alert helpers.

## Dependencies
- Forward declarations for `struct sock`, `struct socket`, `struct net`, and `struct genl_info` are used through included kernel headers in C files.
- UAPI handler class values are consumed indirectly by protocol definitions.

## Integration Points
- Included by every listed handshake C file.
- Separates public kernel TLS handshake APIs from private service internals.
- Provides prototypes for exported and KUnit-visible helpers.

## Risks
- `hr_priv[]` must remain last because allocation uses `kzalloc_flex()`.
- Socket destructor replacement requires `hr_odestruct` to be preserved and restored/daisy-chained correctly.
- Per-net and request flags are bit indexes; callers must use atomic bit operations where races are possible.

## Test/Build Signals
- KUnit tests in `handshake-test.c` validate allocation constraints implied by `handshake_proto`.
- Compile-time consumers validate prototype consistency.
