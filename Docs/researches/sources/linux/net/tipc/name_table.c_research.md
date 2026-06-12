# Research: sources/linux/net/tipc/name_table.c

## Purpose
`name_table.c` implements the TIPC service name table: publication insertion/removal, anycast and multicast lookup, communication group discovery, subscription reporting, local publish/withdraw distribution hooks, netlink dumping, initialization/cleanup, and small destination-list utilities.

## Important APIs/data structures
- `struct service_range` stores one published service interval in an augmented RB tree. It tracks `lower`, `upper`, subtree `max`, local publications, and all publications.
- `struct tipc_service` groups all ranges for a service type, with a publication counter, RB root, hash-chain node, subscription list, lock, and RCU callback.
- `service_range_match_first()` and `service_range_match_next()` search overlapping ranges using the augmented `max` value.
- `tipc_publ_create()`, `tipc_service_create()`, and `tipc_service_create_range()` allocate the table hierarchy.
- `tipc_nametbl_insert_publ()` and `tipc_nametbl_remove_publ()` are low-level insert/remove helpers used by local and remote distribution flows.
- `tipc_nametbl_publish()` and `tipc_nametbl_withdraw()` wrap local publication changes, enforce `TIPC_MAX_PUBL`, call name distribution, and broadcast updates.
- Lookup APIs include `tipc_nametbl_lookup_anycast()`, `tipc_nametbl_lookup_group()`, `tipc_nametbl_lookup_mcast_sockets()`, `tipc_nametbl_lookup_mcast_nodes()`, and `tipc_nametbl_build_group()`.
- Subscription APIs include `tipc_nametbl_subscribe()` and `tipc_nametbl_unsubscribe()`.
- `tipc_nl_name_table_dump()` emits publications over generic netlink with resume cursors.
- `tipc_dest_*()` helpers manage de-duplicated node/port destination lists.

## Control flow
Publication insert starts by allocating a `publication`, finding or creating a `tipc_service`, then creating/finding an exact service range. Duplicate publication keys for the same socket/node are rejected. Local publications also join the range's `local_publ` list, while all publications join `all_publ`. Subscribers on that service are notified of overlaps.

Removal finds the service and exact range, unlinks the matching publication, notifies subscribers, deletes the RB range if empty, and deletes the service if it has no ranges or subscriptions. Local publish/withdraw wrappers update local counts, invoke name distribution, and broadcast returned skbs after dropping `nametbl_lock`.

Lookup flow uses RCU plus the per-service spinlock. Anycast selects local, closest-first legacy, or round-robin global lists and rotates selected publications to the tail. Multicast/group lookups collect matching local sockets, nodes, or group members without ownership transfer of publication structures.

Netlink dump flow walks hash buckets, services, ranges, and publications while maintaining `last_type`, `last_lower`, and `last_key` cursors across `-EMSGSIZE` interruptions. Destination-list helpers allocate simple `tipc_dest` nodes and avoid duplicates.

## Dependencies
- `netlink.h` for `struct tipc_nl_msg` and generic netlink family.
- `name_distr.h` for cluster publication distribution.
- `subscr.h` for subscription overlap reporting/refcounting.
- `bcast.h`, `node.h`, and `addr.h` for broadcast updates, node lists, and scope/address logic.
- `group.h` for group member construction.
- Kernel RB tree augmented callbacks, list sorting, hlist/RCU, locks, and netlink attribute builders.

## Integration points
- Socket bind/unbind paths publish and withdraw service names through this module.
- Message reroute in `msg.c` uses `tipc_nametbl_lookup_anycast()`.
- Multicast/group socket receive and send paths use multicast and group lookup APIs.
- Name distribution applies remote publications through `tipc_nametbl_insert_publ()`/`remove_publ()`.
- Netlink v2 and legacy compat expose table contents through `tipc_nl_name_table_dump()`.
- Node finalization publishes `TIPC_NODE_STATE`, and link up/down publishes `TIPC_LINK_STATE`.

## Risks
- Locking is layered: global `tn->nametbl_lock`, per-service locks, RCU hash traversal, and `cluster_scope_lock` in name distribution. Reordering can deadlock or expose freed services.
- Augmented RB tree metadata must stay correct on insert/erase or overlap lookup can miss ranges.
- Publications have multiple list memberships (`binding_node`, `binding_sock`, `local_publ`, `all_publ`, temporary `list`); missing initialization or cleanup can corrupt unrelated flows.
- Anycast list rotation mutates lookup order under the service lock; callers must not assume stable ordering.
- Netlink dump cursors can report interrupted dumps if the table changes between callbacks.
- `tipc_nametbl_stop()` comments note incomplete RCU cleanup semantics for `tn->nametbl`.

## Test/build signals
- Unit-style coverage should include overlapping ranges, exact duplicate rejection, range deletion, service deletion, and subscription notification ordering.
- Integration tests should cover local publish/withdraw broadcast, remote insert/remove via name distribution, node loss purge, legacy closest-first lookup, and group/multicast lookups.
- Netlink dump tests should force small skb buffers to exercise resume cursors and `NLM_F_DUMP_INTR` behavior.
- KASAN/RCU/lockdep are valuable because this file mixes RCU traversal, spinlocks, and multiple list memberships.
