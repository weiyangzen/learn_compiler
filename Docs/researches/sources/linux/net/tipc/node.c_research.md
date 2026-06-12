# Research: sources/linux/net/tipc/node.c

## Purpose
`node.c` manages TIPC peer nodes, per-peer unicast and broadcast links, node finite-state transitions, discovery/address conflict handling, failover/synchronization, packet receive/transmit routing, node/link netlink operations, monitor integration, optional crypto key operations, diagnostics, and namespace cleanup.

## Important APIs/data structures
- `struct tipc_link_entry` stores one per-bearer unicast link, link lock, MTU, input queue, and media address.
- `struct tipc_bclink_entry` stores a peer broadcast receive link and queues for multicast, arrivals, secondary input, and name-distributor packets.
- `struct tipc_node` is the main peer object: address, kref, rwlock, net namespace, hash/list membership, active link slots, link entries, broadcast entry, action flags, FSM state, preliminary flag, failover/sync state, counts, capabilities, signature, peer ID/string, publication and connection lists, keepalive timer, cleanup deadline, local-container peer namespace, optional crypto RX, and RCU head.
- Node FSM states/events describe local/peer up/down, coming/leaving, failover, and synchronization.
- Lookup/lifetime APIs include `tipc_node_create()`, `tipc_node_find()`, `tipc_node_find_by_id()`, `tipc_node_get()`, and `tipc_node_put()`.
- Link state APIs include `tipc_node_check_dest()`, `tipc_node_delete_links()`, `tipc_node_apply_property()`, `tipc_node_get_mtu()`, `tipc_node_is_up()`, and `tipc_node_get_linkname()`.
- Transmission APIs include `tipc_node_xmit()`, `tipc_node_xmit_skb()`, `tipc_node_distr_xmit()`, and `tipc_node_broadcast()`.
- Receive entry point is `tipc_rcv()`.
- Netlink APIs cover node dumps, link get/set/dump/reset-stats, peer removal, monitor get/set/dump, monitor peers, and optional crypto key set/flush.

## Control flow
Node creation is serialized by `tn->node_list_lock`. Existing nodes are found by address or peer ID, preliminary nodes can be upgraded to real nodes, and capabilities are propagated to existing links. New nodes initialize locks, queues, timer, broadcast receive link, list/hash entries, and cluster capability aggregation.

Discovery uses `tipc_node_check_dest()` to evaluate signature match, media address match, and link-up state. Depending on the combination, it responds, flags duplicate addresses, accepts new media/signature state, creates a link, or resets an existing link.

Link-up flow establishes the link FSM, updates working link count, active link slots, MTU, bearer/broadcast destination counts, node FSM contact state, monitor/name publications, and synchronization when a second link appears. Link-down flow selects replacement active links, resets or fails over the broken link, updates broadcast counts, queues socket error notifications if contact is lost, and sends reset/failover tunnel packets.

Receive flow starts at `tipc_rcv()`: optional crypto decrypt, message validation, discovery/broadcast handling for non-sequenced messages, destination check, node lookup, broadcast ack/sync handling, fast path link receive for fully up peers, slower `tipc_node_check_state()` for tunnel/failover/sync states, then dispatches resulting link-up/down events, name-distributor queues, multicast queues, socket input, and bearer xmit queues.

Transmit flow handles own-node loopback, local-container fast path via `peer_net`, active-link selection by selector bit, `tipc_link_xmit()`, bearer xmit, congestion-triggered link down, distributor fan-out, and broadcast-vs-replicast selection.

Netlink flow walks node/link lists under RCU and node locks with resume cursors. Link setters locate links by name and update tolerance, priority, or window. Monitor and crypto operations bridge to monitor and crypto subsystems.

## Dependencies
- `link.h` for unicast/broadcast link creation, FSM, xmit/rcv, stats, tunnel/failover, and property operations.
- `name_distr.h` and `name_table.h` for link/node state publications and distributed name updates.
- `socket.h` for socket receive, multicast receive, and connected-socket error notification.
- `bcast.h` for broadcast link state, peer add/remove, ack/sync, and mode toggling.
- `monitor.h` for peer up/down/remove and monitor netlink data.
- `discover.h` for discovery receive.
- `netlink.h` for reply family/policies.
- `trace.h` for tracing and dumps.
- `crypto.h` under `CONFIG_TIPC_CRYPTO`.
- Kernel RCU, timers, krefs, locks, skb queues, RTNL, and net namespace iteration.

## Integration points
- Bearer/discovery code calls `tipc_node_check_dest()` and `tipc_rcv()`.
- Link code reports events that node code translates into state transitions and monitor/name-table updates.
- Name distribution packets are received through per-node broadcast queues and drained by `tipc_named_rcv()`.
- Socket layer receives data/error queues from `tipc_sk_rcv()` and multicast receive helpers.
- Netlink v2 and legacy compat expose node/link/monitor/peer/key operations through these functions.
- Network namespace cleanup clears `peer_net` references in other namespaces.

## Risks
- The node FSM is complex and illegal events are only logged. Missing a transition can stall failover or keep peers unreachable.
- Locking spans node rwlocks, per-link spinlocks, node-list lock, RCU, RTNL, bearer locks, and name-table calls deferred through `tipc_node_write_unlock()`. Lock ordering regressions are high risk.
- `tipc_node_find_by_name()` returns a node pointer found under RCU without taking a kref, so callers depend on surrounding lifetime assumptions.
- Active link slot updates and failover selection must stay consistent with `working_links`, bearer destination counts, and broadcast peer state.
- skb ownership varies across receive/xmit helpers; paths must avoid freeing packets after handing them to link/socket/bearer code.
- Local-container `peer_net` routing depends on namespace liveness checked with RCU and `check_net()`.
- Optional crypto paths introduce alternate receive lookup by encrypted header address or node ID and preliminary node creation for per-node keys.

## Test/build signals
- Build with and without `CONFIG_TIPC_CRYPTO` and with multiple bearer/media configurations.
- Integration tests should exercise discovery permutations, duplicate address handling, link up/down, two-link failover, synchronization, broadcast receive, name-distributor receive, local loopback, local-container xmit, peer removal, and namespace cleanup.
- Netlink tests should cover node dump, link dump/get/set/reset-stats, monitor get/set/dump, peer removal, and crypto key operations when enabled.
- Runtime instrumentation from tracepoints, lockdep, KASAN, and fault injection is important due to concurrent state and skb ownership.
