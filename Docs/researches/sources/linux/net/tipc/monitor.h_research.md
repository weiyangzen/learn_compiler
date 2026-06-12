# Research: sources/linux/net/tipc/monitor.h

## Purpose
`monitor.h` defines the public monitor interface used by TIPC link and node code. It exposes the per-link monitor state cache, monitor lifecycle hooks, peer up/down/remove notifications, payload prepare/receive functions, threshold management, netlink dump helpers, and the maximum serialized domain record size.

## Important APIs/data structures
- `struct tipc_mon_state` is stored by a link endpoint. It caches local monitor list generation, peer domain generation, acknowledged local generation, and booleans for monitoring, probing, reset, and synchronization.
- Lifecycle APIs: `tipc_mon_create()` and `tipc_mon_delete()`.
- Peer lifecycle APIs: `tipc_mon_peer_up()`, `tipc_mon_peer_down()`, `tipc_mon_remove_peer()`, and `tipc_mon_reinit_self()`.
- Protocol APIs: `tipc_mon_prep()`, `tipc_mon_rcv()`, and `tipc_mon_get_state()`.
- Netlink APIs: threshold set/get, monitor summary dump, and monitor peer dump.
- `tipc_max_domain_size` exposes the maximum payload allocation needed for monitor domain data.

## Control flow
Bearer setup creates a monitor per bearer. Link state-message construction calls `tipc_mon_prep()` with the link's `tipc_mon_state`; incoming state messages call `tipc_mon_rcv()` with the same state. Link timeout calls `tipc_mon_get_state()` to decide whether to monitor, probe, or reset. Node/link lifecycle notifies peer up/down/removal, and namespace address reinitialization updates self records.

## Dependencies
The header includes `netlink.h` for `struct tipc_nl_msg` and related generic netlink declarations. It references `struct net` and TIPC scalar types.

## Integration points
- `link.c` embeds `struct tipc_mon_state` inside `struct tipc_link`.
- `monitor.c` stores monitor instances in `tipc_net(net)->monitors[bearer_id]`.
- Netlink command handlers call monitor dump and threshold APIs.

## Risks
- `tipc_mon_state` is per-link state and must be reset when links reset; stale `synched`, generation, or reset flags can change probing behavior.
- `tipc_max_domain_size` is an external constant used for protocol message sizing; mismatches with implementation struct size would corrupt state-message payload layout.
- Callers must pass the correct bearer ID because monitors are per bearer, not per node.

## Test/build signals
- Compile link and monitor code together after any struct or prototype change.
- Link timeout tests should verify `monitoring`, `probing`, and `reset` flags across state message exchanges and link resets.
