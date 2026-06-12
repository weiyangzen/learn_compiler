# Research: sources/linux/net/tipc/name_table.h

## Purpose
`name_table.h` defines the exported TIPC name-table structures and lookup/publish/subscribe APIs used by sockets, node/link state, name distribution, multicast/group routing, and netlink diagnostics.

## Important APIs/data structures
- Constants include internal name types such as `TIPC_ZM_SRV`, `TIPC_PUBL_SCOPE_NUM`, hash size `TIPC_NAMETBL_SIZE`, and wildcard lookup scope `TIPC_ANY_SCOPE`.
- `struct publication` represents one service binding. It stores service range, socket address, scope, unique key/id, node and socket binding-list links, local/all publication links, temporary ordering list, and RCU head.
- `struct name_table` stores service hash buckets, local node-scope and cluster-scope publication lists, a lock for cluster-scope distribution, local publication count, replicast destination count, and name-distributor send sequence.
- Lookup APIs cover anycast, multicast sockets, multicast nodes, group destinations, and group construction.
- Mutation APIs cover local publish/withdraw and low-level insert/remove used for remote updates.
- Subscription APIs attach and detach `tipc_subscription` objects.
- Lifecycle APIs initialize and stop the per-net name table.
- `struct tipc_dest` and `tipc_dest_*()` manage node/port destination lists.

## Control flow
Callers publish a `tipc_uaddr` and `tipc_socket_addr` to receive a `publication` pointer. Local unbind withdraws by the same address/socket/key tuple. Remote name distribution bypasses local broadcast and calls insert/remove directly. Lookups consume a `tipc_uaddr` and either return one socket address, build a list of destination ports/nodes, or populate a `tipc_group`.

## Dependencies
- Forward-declares TIPC subscription, publication list, node list, group, and unified address types to avoid heavy includes.
- Relies on `struct tipc_service_range` and `struct tipc_socket_addr` from the broader TIPC address/socket definitions.
- Uses kernel list and RCU types.
- Netlink dumping depends on skb and netlink callback types.

## Integration points
- Used by `msg.c` for named destination rerouting.
- Used by `name_distr.c` for distributed publication payloads and local lists.
- Used by socket/group/multicast code for bind, unbind, and delivery lookup.
- Used by `net.c`/`node.c` to publish node and link state service names.
- Exposed through `netlink.c` and `netlink_compat.c` via `tipc_nl_name_table_dump()`.

## Risks
- Publication structures have many list roles; ownership conventions must be observed by all callers.
- `name_table` fields are protected by different locks. Users need the correct lock context for service table versus cluster-scope distribution lists.
- `TIPC_NAMETBL_SIZE` must remain a power of two for the implementation hash function.
- The direct insert/remove APIs can bypass local counters and distribution, so they must only be used in the intended remote-update contexts.

## Test/build signals
- Header coverage should include modules that publish, withdraw, lookup, subscribe, distribute, and dump name-table state.
- Tests should verify that local and remote publication lifetimes free through RCU without stale list links.
- Build failures here typically surface as broad TIPC breakage because this header is a cross-module contract.
