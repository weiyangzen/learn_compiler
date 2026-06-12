# Research: sources/linux/net/tipc/group.c

## Purpose
`group.c` implements TIPC socket group membership, member event handling, group unicast/multicast filtering, broadcast sequence tracking, and group-level flow control. It maintains local knowledge of remote group members and controls advertised receive windows so active senders are limited while idle members retain a small allowance.

## Important APIs/data structures
- `enum mbr_state` tracks a member through joining, published, joined, pending, active, reclaiming, remitted, and leaving states.
- `struct tipc_member` is keyed by node/port in an rbtree and also participates in lists for active, pending, and small-window management. It tracks deferred packets, advertised window, receive window, broadcast receive next, sync point, and acked broadcast sequence.
- `struct tipc_group` owns member tree/lists, destination node list, namespace, subscription ID, group type/instance/scope, local port ID, counters, broadcast sequence, ackers, and flags for loopback/member events/open state.
- Public APIs create/join/delete groups, add members, expose destination lists/self service range, check congestion, filter incoming messages, process group protocol and member events, update receive windows, and fill socket diagnostics.

## Control flow
Group creation initializes the member tree, lists, destination list, flags, and a topology-server subscription for the requested type/scope. `tipc_group_join()` sends `GRP_JOIN_MSG` to known members and recalculates socket receive buffer needs. Member publications arrive through `tipc_group_member_evt()`: new members are created in `MBR_PUBLISHED`, sent a join message, and later become `MBR_JOINED` when the protocol handshake completes.

`tipc_group_proto_rcv()` handles protocol messages. Join messages establish broadcast sync points and advertised windows; leave messages generate withdrawal events; advertise messages increase sender windows; ack messages release broadcast ack wait; reclaim/remit messages move active receive credit between members.

User data arrives through `tipc_group_filter_msg()`. It validates that the message is in-group, from a sender-capable member, and not older than the expected broadcast sequence. Broadcast and multicast messages are sorted by broadcast sequence into a member defer queue, delivered in order, acked when requested, and used to trigger receive-window updates. Member event messages are optionally delivered to the user and can delete leaving members.

Transmit-side congestion checks use `tipc_group_cong()` for unicast/member sends and `tipc_group_bc_cong()` for broadcast/multicast. They inspect per-member windows and issue immediate advertisements when needed to avoid mutual blocking.

## Dependencies
The file depends on TIPC core, address helpers, broadcast, topology server subscriptions, message helpers, socket definitions, node state, name table, and subscription definitions. It uses kernel rbtree/list/sk_buff utilities and TIPC node distribution transmit.

## Integration points
- Socket code owns `struct tipc_group` through create/join/delete and uses open/wakeup state for send blocking.
- Topology server events feed `tipc_group_member_evt()`.
- Link receive paths route group protocol and group multicast/broadcast data to group queues.
- Name/destination routing uses `tipc_group_dests()` and `tipc_group_exclude()`.
- Sock_diag calls `tipc_group_fill_sock_diag()`.

## Risks
- Membership state transitions span topology events and protocol messages; receiving them in different orders is expected and must not lose events or double-add members.
- Broadcast sequence sorting and deferred queues are per member. Incorrect `bc_rcv_nxt` handling can drop valid multicasts or deliver out of order.
- Flow-control arithmetic uses `u16` advertised/window counters and constants derived from maximum message size; underflow or stale advertised values can keep a group closed.
- Reclaim/remit active-member logic assumes list membership matches state. Any missed `list_del_init()` or active count decrement can starve pending members.
- `tipc_group_delete_member()` frees the member but does not purge its deferred queue; callers must purge where needed before deletion.

## Test/build signals
- Build tests should cover group support with socket diagnostics and topology subscriptions.
- Runtime tests should include publication before join, join before publication, member withdrawal with and without node down, loopback disabled, multicast to another instance, broadcast ACK waits, flow-control open/closed wakeups, and reclaim/remit transitions under many active senders.
- Sock_diag output should include group ID, instance, broadcast send next, scope, and open flag when present.
