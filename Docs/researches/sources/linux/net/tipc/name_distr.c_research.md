# Research: sources/linux/net/tipc/name_distr.c

## Purpose
`name_distr.c` distributes TIPC service publications and withdrawals between nodes, handles bulk replay when a peer comes up, receives ordered name-table updates, purges publications for failed nodes, and reinitializes local publication node addresses after network identity changes.

## Important APIs/data structures
- `sysctl_tipc_named_timeout` is the named service timeout default.
- `publ_to_item()` serializes a `struct publication` into a network-order `struct distr_item`.
- `named_prepare_buf()` allocates an internal `NAME_DISTRIBUTOR` skb with `PUBLICATION` or `WITHDRAWAL` type.
- `tipc_named_publish()` adds a local publication to the node-scope or cluster-scope list and, for cluster scope, returns a single publication message.
- `tipc_named_withdraw()` removes a publication from the local distribution list and returns a withdrawal message for cluster-scope publications.
- `named_distribute()` packs all cluster-scope publications into an MTU-sized buffer chain for a newly reachable node.
- `tipc_named_node_up()` updates replicast destination accounting and sends the bulk publication replay.
- `tipc_publ_notify()` and `tipc_publ_purge()` remove all publications associated with a failed remote node.
- `tipc_update_nametbl()` applies one publication/withdrawal item to the local name table.
- `tipc_named_dequeue()` enforces receive ordering for non-legacy distributor updates and bulk-open sequencing.
- `tipc_named_rcv()` drains queued name distributor skbs under the name-table lock.
- `tipc_named_reinit()` rewrites local publication node addresses after local address finalization.

## Control flow
Local publication starts in `tipc_nametbl_publish()`, which inserts the publication under the name-table lock and calls `tipc_named_publish()`. Node-scope publications are only linked locally. Cluster-scope publications are added to `nt->cluster_scope`, encoded into a `distr_item`, assigned `nt->snd_nxt`, marked non-legacy, and later broadcast or replicast by the caller.

When a node comes up, `tipc_named_node_up()` records whether the peer lacks `TIPC_NAMED_BCAST`, snapshots the next sequence number, and calls `named_distribute()` while holding `cluster_scope_lock` for reading. The bulk replay packs multiple `distr_item` records per skb according to the peer MTU, marks bulk and last-bulk, and sends the chain with `tipc_node_xmit()`.

Receive flow puts packets into per-node broadcast/name queues. `tipc_named_rcv()` takes `tn->nametbl_lock`, repeatedly dequeues acceptable messages, converts each payload item back to a service range/socket/key, and inserts/removes publications. New remote publications are subscribed to the originating node so they can be purged on node loss.

## Dependencies
- `msg.h` for internal message construction and distributor sequence/bulk flags.
- `name_table.h` for `struct publication` and insert/remove operations.
- `link.h` and node APIs for MTU lookup, transmission, node subscribe/unsubscribe, and broadcast/replicast capabilities.
- `tipc_net` state for `nametbl_lock`, own address, and publication destination counters.
- Kernel list, skb queue, byte order, and RCU freeing APIs.

## Integration points
- Called by `name_table.c` during local publish/withdraw and by `node.c` when nodes come up or go down.
- Node receive paths call `tipc_named_rcv()` when the per-node `namedq` has pending distributor packets.
- Remote publication lifetimes are tied to `node->publ_list` through `tipc_node_subscribe()` and `tipc_node_unsubscribe()`.
- Broadcast mode selection interacts through `nt->rc_dests`, which tracks peers that still need replicated named updates.

## Risks
- Ordered receive depends on correct `rcv_nxt`/`open` handling. Losing the last bulk marker or mishandling legacy packets can stall or misorder updates.
- `named_distribute()` assumes at least one skb when it sets last-bulk on `skb_peek_tail(list)`; empty cluster-scope lists need careful handling in callers and tests.
- Lock ordering between `tn->nametbl_lock`, `cluster_scope_lock`, and node locks must remain consistent with name-table and node code.
- Publication lists use RCU/list membership for several roles; missing `list_del` or double deletion can corrupt node or name-table state.
- Failed allocation during publication distribution logs and drops the update, requiring higher-level protocol recovery.

## Test/build signals
- Build with normal TIPC networking to cover exported functions.
- Exercise cluster-scope and node-scope publish/withdraw paths, including duplicate withdrawals and remote node loss.
- Test peers with and without `TIPC_NAMED_BCAST` to validate `rc_dests` accounting and replay behavior.
- Packet tests should include legacy distributor packets, bulk sequences, out-of-order non-legacy sequence numbers, and malformed item counts.
