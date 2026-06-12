# Research: sources/linux/net/tipc/group.h

## Purpose
`group.h` declares the socket-facing interface for TIPC group unicast, multicast, membership, flow-control, and diagnostics. It hides the internal member/group structures while exposing operations used by socket, topology, and receive paths.

## Important APIs/data structures
- `struct tipc_group` and `struct tipc_member` are opaque handles.
- Creation/lifecycle APIs: `tipc_group_create()`, `tipc_group_join()`, and `tipc_group_delete()`.
- Membership and identity APIs: `tipc_group_add_member()`, `tipc_group_dests()`, `tipc_group_self()`, and `tipc_group_exclude()`.
- Receive/protocol APIs: `tipc_group_filter_msg()`, `tipc_group_member_evt()`, and `tipc_group_proto_rcv()`.
- Flow-control APIs: `tipc_group_update_bc_members()`, `tipc_group_cong()`, `tipc_group_bc_cong()`, `tipc_group_update_rcv_win()`, `tipc_group_bc_snd_nxt()`, and `tipc_group_update_member()`.
- Diagnostic API: `tipc_group_fill_sock_diag()`.

## Control flow
Socket code creates a group from a user request, joins once the socket is ready, and deletes it on socket teardown. Topology events add/update members through member event handling. Link/socket receive paths pass group protocol and data queues to the group module, which may return user-deliverable skbs and protocol responses. Send paths query congestion and update windows after sending.

## Dependencies
The header includes only `core.h` and forward-declares TIPC message/group/member types. Its APIs reference `struct net`, `struct sk_buff_head`, `struct tipc_group_req`, `struct tipc_service_range`, `struct tipc_nlist`, `struct tipc_msg`, and `struct sk_buff`.

## Integration points
- TIPC sockets own group instances and use congestion/open status to block or wake senders.
- Receive paths demultiplex group protocol and data to these functions.
- Diagnostic code includes group information through `tipc_group_fill_sock_diag()`.

## Risks
- Most APIs assume socket or node locking is handled by the caller; the header does not encode locking requirements.
- Opaque `struct tipc_member *` returned through `tipc_group_cong()` is only meaningful while the group remains stable.
- Callers must preserve queue ownership: functions may consume, requeue, or append skbs.

## Test/build signals
- Compile all users to catch signature drift between socket/link/group code.
- Queue ownership tests should verify that input and xmit queues contain expected skbs after protocol, data, and event handling.
