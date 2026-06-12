# Research: sources/linux/net/tipc/monitor.c

## Purpose
`monitor.c` implements per-bearer TIPC link monitoring for larger clusters. It keeps an ordered circular peer list, exchanges compact domain records between peers, assigns monitoring roles, detects suspected lost peers through indirect reports, prepares monitor payloads for link state messages, and exposes monitor state through netlink.

## Important APIs/data structures
- `struct tipc_mon_domain` is the exchanged domain record: length, generation, acknowledged generation, member count, up bitmap, and up to `MAX_MON_DOMAIN` member addresses.
- `struct tipc_peer` tracks one peer's address, most recent domain record, hash/list membership, applied domain count, down counter, and role flags (`is_up`, `is_head`, `is_local`).
- `struct tipc_monitor` owns peer hash buckets, circular ordered list anchored at self, peer count, lock, cached outgoing local domain, generation counters, namespace, and maintenance timer.
- `tipc_mon_create()`/`tipc_mon_delete()` allocate and free per-bearer monitors.
- `tipc_mon_peer_up()`, `tipc_mon_peer_down()`, and `tipc_mon_remove_peer()` update peer list and roles.
- `tipc_mon_prep()` and `tipc_mon_rcv()` serialize/deserialize domain records piggybacked on link protocol state messages.
- Netlink APIs set/get threshold and dump monitor/peer records.

## Control flow
Monitor creation builds a self peer with an empty local domain and starts a periodic timer. When a peer comes up, it is added to the hash table and circular address-ordered list, marked up, neighboring domain applications are recalculated, and roles are reassigned. When a peer goes down or is removed, its domain is detached/freed, affected members may be marked for probing, local domain cache is updated if self is the relevant head, and roles are reassigned.

Local domain size is `ceil(sqrt(peer_cnt))` capped at `MAX_MON_DOMAIN`, minus self for member count. `mon_update_local_domain()` writes native and network-byte-order cached records and bumps generation when membership or up bitmap changes. `mon_apply_domain()` matches a peer's advertised member list against the local circular peer order to determine how many entries can be trusted. `mon_assign_roles()` walks from a head peer and marks which peers are domain heads or local members to monitor.

On receive, `tipc_mon_rcv()` validates domain length/member count/generation, initializes per-link sync state, drops duplicates unless probing, stores the converted domain, applies it, identifies lost members based on before/after records, and updates roles. On send, `tipc_mon_prep()` emits no valid record when monitoring is inactive, a short ACK-only dummy record when the peer has acked the latest local generation, or the full cached domain otherwise.

`tipc_mon_get_state()` is called by link timeout logic to decide whether a peer should be monitored, probed, or reset after repeated down reports.

## Dependencies
The file depends on generic netlink, TIPC core, address helpers, monitor header, and bearer helpers. It uses TIPC hash functions, namespace monitor arrays, bearer names, generation comparison helpers, rwlocks, hlist/list utilities, timers, and netlink attribute building.

## Integration points
- Link protocol state messages carry monitor payloads prepared and consumed by this file.
- Link timeout asks for `struct tipc_mon_state` to decide keepalive/probe/reset behavior.
- Node/link lifecycle calls peer up/down/remove and self reinitialization.
- Netlink monitor commands read threshold and dump monitor peer/domain state.
- Bearer IDs index `tipc_net(net)->monitors`.

## Risks
- Domain records are trusted only if they match circular peer ordering. Any ordering bug in peer insertion/removal affects applied counts and monitoring responsibility.
- Generation arithmetic and ACK-only records must stay synchronized with per-link `tipc_mon_state`; stale generations can cause unnecessary probing or missed updates.
- `mon_identify_lost_members()` increments `down_cnt` based on indirect peer reports. False positives can trigger link reset after `MAX_PEER_DOWN_EVENTS`.
- Active monitoring is disabled below `mon_threshold`; crossing that threshold frees domains and changes behavior, so threshold changes need careful testing.
- Netlink dumps iterate under read lock but may return `-EMSGSIZE` mid-list with `prev_node` continuation state.

## Test/build signals
- Tests should cover threshold inactive/active transitions, peer add/remove ordering around address wrap, domain record validation failures, duplicate generation handling, ACK-only payloads, indirect lost-member probing, reset after repeated reports, and monitor deletion while timer is active.
- Netlink monitor dump tests should validate monitor summary, peer flags, domain generation, up map, member list, and continuation on small skb buffers.
