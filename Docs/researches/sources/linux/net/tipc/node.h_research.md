# Research: sources/linux/net/tipc/node.h

## Purpose
`node.h` declares TIPC node capability bits and the public node-management API used by discovery, bearer, link, broadcast, socket, name distribution, netlink, monitor, crypto, and network-namespace cleanup code.

## Important APIs/data structures
- Capability bits include support for SYN, broadcast synchronization/state NACK/rcast, block flow control, 128-bit node IDs, link protocol sequence numbers, multicast RB control, gap ACK blocks, enhanced tunnels, Nagle, and named broadcast.
- `TIPC_NODE_CAPABILITIES` is the aggregate set supported by this code version.
- `INVALID_BEARER_ID` marks absent active links.
- Node identity/lifetime APIs: `tipc_node_get_id()`, `tipc_node_get_addr()`, `tipc_node_get_id_str()`, `tipc_node_get()`, `tipc_node_put()`, and `tipc_node_create()`.
- Optional crypto lookup APIs return per-node RX crypto handles.
- Discovery/address APIs: `tipc_node_try_addr()` and `tipc_node_check_dest()`.
- Link/node lifecycle APIs: `tipc_node_stop()`, `tipc_node_delete_links()`, `tipc_node_apply_property()`, `tipc_node_get_linkname()`, `tipc_node_get_mtu()`, and `tipc_node_is_up()`.
- Transmission APIs: `tipc_node_xmit()`, `tipc_node_distr_xmit()`, `tipc_node_xmit_skb()`, and `tipc_node_broadcast()`.
- Publication/connection tracking APIs: `tipc_node_subscribe()`, `tipc_node_unsubscribe()`, `tipc_node_add_conn()`, and `tipc_node_remove_conn()`.
- Netlink APIs expose node, link, monitor, peer removal, and optional crypto key operations.
- `tipc_node_pre_cleanup_net()` clears cross-namespace peer references before namespace teardown.

## Control flow
The header presents node management as the boundary between transport links and higher layers. Discovery creates/checks nodes and links; transmitters enqueue traffic through node APIs; receive code in `node.c` dispatches into links/sockets; name distribution subscribes remote publications to nodes; netlink calls dump and configuration functions.

## Dependencies
- Includes `addr.h`, `net.h`, `bearer.h`, and `msg.h` for address, per-net, bearer, skb, and message types.
- Uses forward-visible kernel networking types such as `struct net`, `struct sk_buff`, `struct sk_buff_head`, `struct genl_info`, and `struct netlink_callback`.
- Optional crypto APIs depend on `CONFIG_TIPC_CRYPTO`.

## Integration points
- Bearer code depends on node receive/transmit and link delete/property propagation.
- Name distribution depends on publication subscribe/unsubscribe and node-up/down notifications.
- Socket code depends on connection tracking, MTU lookup, and node reachability.
- Netlink registration maps node-related command IDs to the prototypes declared here.
- Broadcast and monitor subsystems are coordinated by node state transitions.

## Risks
- Capability bits are negotiated cluster-wide; adding or changing bits affects behavior in link, broadcast, name distribution, and tunnel code.
- Several APIs consume skb queues or skbs; callers must follow ownership expectations from `node.c`.
- Locking expectations are mostly implementation-defined, so new callers should avoid holding unrelated locks across node APIs unless existing call patterns prove it is safe.
- Optional crypto function availability changes with build configuration.

## Test/build signals
- Build coverage should include all node API callers and both crypto configurations.
- Integration tests should verify behavior across mixed-capability peers and missing/invalid bearer IDs.
- Netlink command tests validate that declared handlers remain wired to the operation table.
