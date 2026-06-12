# Research: sources/linux/net/ipv4/protocol.c

## Purpose
This file maintains IPv4 protocol dispatch tables. It allows protocol implementations and offload handlers to register or unregister handlers by IP protocol number.

## Important APIs and data structures
- `inet_protos[MAX_INET_PROTOS]` is the RCU-read table of `struct net_protocol` handlers.
- `inet_offloads[MAX_INET_PROTOS]` is the RCU-read table of `struct net_offload` handlers.
- `inet_add_protocol()` and `inet_del_protocol()` atomically install and remove protocol handlers.
- `inet_add_offload()` and `inet_del_offload()` do the same for offload handlers.

## Control flow
Add operations use `cmpxchg()` to install a handler only when the slot is currently `NULL`, returning `0` on success and `-1` if occupied. Delete operations use `cmpxchg()` to clear the slot only when the current pointer matches the caller's handler. After deletion they call `synchronize_net()` so packet-processing readers have left RCU/net critical sections before the handler can be freed.

## Dependencies
The file depends on cache/read-mostly annotations, module exports, netdevice synchronization, spinlock-era atomic pointer exchange semantics, and definitions from `net/protocol.h`.

## Integration points
The exported symbols are used by IPv4 transport and extension protocol modules to participate in IP input dispatch and offload processing. The global arrays are also exported for protocol dispatch users that read them under RCU.

## Risks
Registration failure is signaled as `-1` rather than a specific errno, so callers need to handle legacy semantics. Correct deletion requires passing the exact pointer originally registered. Missing `synchronize_net()` would risk use-after-free by packet readers; conversely, registration does not wait because replacing a NULL slot is immediately visible.

## Test and build signals
Build signals are exported symbol availability. Runtime tests should cover registering an empty slot, rejecting duplicate registration, deleting only the matching pointer, safe module unload after deletion, and packet dispatch observing handlers under RCU.
