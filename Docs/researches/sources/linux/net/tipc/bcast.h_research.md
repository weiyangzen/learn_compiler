# Research: sources/linux/net/tipc/bcast.h

## Purpose
`bcast.h` declares the internal interface for TIPC broadcast and multicast support. It exposes broadcast link modes, multicast destination lists, method-selection state, public broadcast APIs, and lock helpers for the per-net broadcast link.

## Important APIs/Data Structures
Constants include `TIPC_METHOD_EXPIRE`, `BCLINK_MODE_BCAST`, `BCLINK_MODE_RCAST`, and `BCLINK_MODE_SEL`. `struct tipc_nlist` tracks a destination list, the local node ID, remote count, and whether local delivery is needed. `struct tipc_mc_method` records whether replicast was used, whether the choice is mandatory, a deferred queue, and the expiry time for reevaluation.

The header declares broadcast lifecycle, peer management, transmit/receive, ACK/sync handling, netlink configuration, stats reset, mode/ratio getters, multicast duplicate filtering, and `tipc_nlist_*()` helpers.

## Control Flow
Callers initialize a `tipc_nlist`, add/delete nodes, pass it with a `tipc_mc_method` to multicast transmit, and allow `bcast.c` to choose or honor the transmission method. Receive-side callers feed broadcast data, ACKs, and sync messages into the broadcast link. Inline lock helpers wrap `tipc_net(net)->bclock`, and `tipc_bc_sndlink()` retrieves the per-net broadcast send link.

## Dependencies
The header depends on `core.h`, TIPC link/message/netlink forward declarations, sk_buff queues through included core headers, and the per-net fields `bclock` and `bcl` in `struct tipc_net`.

## Integration Points
`core.c` uses lifecycle APIs. Bearer, node, link, socket, and netlink code use transmit, receive, peer, and configuration APIs. `tipc_bclink_name` and `sysctl_tipc_bc_retruni` are externs shared with other TIPC components.

## Risks
The header exposes lock helpers, so callers must follow expected lock ordering with node, RCU, and bearer locks. `struct tipc_mc_method` carries state across sends; stale `expires` or `rcast` values can affect method choice. Destination-list ownership must be clear because `tipc_nlist_purge()` frees remote list entries.

## Test/Build Signals
Useful signals include compile coverage for all declarations, multicast callers initializing and purging `tipc_nlist`, lockdep coverage for `tipc_bcast_lock()`, netlink broadcast property tests, and receive tests for broadcast data, ACK, and sync paths.
