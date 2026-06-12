# Research: sources/linux/drivers/net/wireguard/peer.h

## Purpose
This header defines the WireGuard peer object, endpoint representation, and peer lifecycle APIs.

## Important APIs/Data Structures
- `struct endpoint` stores remote address plus source address/interface cache for IPv4 or IPv6 routing.
- `struct wg_peer` owns per-peer queues, endpoint/cache, Noise handshake/keypairs, timers, work items, cookie state, public-key hash node, byte counters, allowed-IP list, NAPI object, refcount, and internal id.
- `wg_peer_create()`, `wg_peer_get_maybe_zero()`, `wg_peer_get()`, `wg_peer_put()`, `wg_peer_remove()`, and `wg_peer_remove_all()` define the lifetime contract.
- `wg_peer_init()` / `wg_peer_uninit()` expose peer cache lifecycle.

## Control Flow
The header has only inline refcount acquisition through `wg_peer_get()`. The struct fields encode how packet processing moves from staged queues to crypto queues and then to per-peer serialized transmit/receive completion.

## Dependencies
It includes device, noise, cookie, netfilter, spinlock, kref, and destination cache definitions.

## Integration Points
- Embedded into lookup tables by public key and index.
- Used by socket code for endpoint updates, send/receive code for queues/counters, timers for session behavior, and netlink for configuration/dumps.

## Risks
- The peer object crosses many asynchronous contexts: timers, workqueues, NAPI, RCU, and netlink.
- Endpoint and handshake fields have separate locks; callers must use the correct one.
- Refcount helpers assume non-null live peers; use `wg_peer_get_maybe_zero()` when lookup races with deletion.

## Test/Build Signals
- Compile coverage is broad across all WireGuard implementation files.
- Runtime signals include packet send/receive under concurrent peer updates, keepalive timers, endpoint roaming, and peer deletion.
