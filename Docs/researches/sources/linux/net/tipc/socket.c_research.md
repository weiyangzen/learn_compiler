# Research: sources/linux/net/tipc/socket.c

## Purpose

`socket.c` implements the AF_TIPC socket layer. It registers the TIPC protocol family, creates per-socket `struct tipc_sock` instances, implements datagram/RDM/SEQPACKET/STREAM `proto_ops`, routes send and receive paths through the TIPC name table, node, link, broadcast, and group subsystems, and exposes socket and publication state to netlink diagnostics.

## Important APIs/Data Structures

- `struct tipc_sock` embeds `struct sock` and tracks the TIPC port id, prebuilt protocol header, publications, congestion lists, send/receive windows, peer address, multicast method, optional group, Nagle/backlog accounting, and connection address type.
- Socket operations are split into `msg_ops`, `packet_ops`, and `stream_ops`, all sharing release, bind, connect, getname, poll, ioctl, shutdown, setsockopt, and getsockopt handlers while differing in accept/listen and send/receive behavior.
- Exported or cross-file APIs include `tipc_socket_init()`, `tipc_socket_stop()`, `tipc_sk_rcv()`, `tipc_sk_mcast_rcv()`, `tipc_sk_reinit()`, `tipc_sk_rht_init()`, `tipc_sk_rht_destroy()`, `tipc_sk_bind()`, `tsk_set_importance()`, `tipc_nl_sk_walk()`, `tipc_dump_start()`, `tipc_dump_done()`, `tipc_sk_fill_sock_diag()`, `tipc_nl_sk_dump()`, `tipc_nl_publ_dump()`, `tipc_sock_get_portid()`, and receive-limit helpers.
- The per-net socket index is an rhashtable keyed by `portid`, with `tsk_rht_params` and lookup/insert/remove helpers.
- Flow control uses receive-buffer-derived windows, advertised blocks, peer ACKs, `snt_unacked`, `rcv_unacked`, link congestion state, and per-socket write/backlog queues.

## Control Flow

`tipc_socket_init()` registers `tipc_proto` and AF_TIPC family creation. `tipc_sk_create()` validates the socket type, allocates `struct tipc_sock`, inserts it into the per-net rhashtable, initializes the base TIPC header, socket callbacks, receive buffer defaults, timer, port id, and initial send/receive windows.

Send paths normalize destination addressing and then call lower TIPC services. Connectionless sends use `tipc_sendmsg()` and `__tipc_sendmsg()` for named, multicast, group, anycast, and direct socket addressing. Stream and packet sockets use `tipc_sendstream()`, `__tipc_sendstream()`, or `tipc_send_packet()` with connection wait and segmentation behavior. Group sends dispatch through group unicast, anycast, broadcast, or multicast helpers.

Receive paths enter through `tipc_sk_rcv()` or `tipc_sk_mcast_rcv()`. Incoming SKBs are looked up by destination port, cloned for multicast recipients when needed, filtered by socket state and peer identity, then queued to the socket receive queue or backlog. Connection protocol messages are handled by `tipc_sk_proto_rcv()` and `tipc_sk_conn_proto_rcv()` for ACKs, probes, wakeups, FINs, and connection setup.

Connection setup validates addresses in `tipc_connect()`, sends SYN-style setup messages, waits in `tipc_wait_for_connect()`, and finalizes peer fields through `tipc_sk_finish_conn()`. Passive open uses `tipc_listen()`, `tipc_accept()`, and queued SYN messages. Shutdown and release flush delayed sends, reject or discard receive queues according to socket type, leave groups, withdraw name publications, remove the port from the hash table, and defer the final sock put through RCU.

Netlink dump helpers walk the socket rhashtable, lock each socket, emit connection/publication/stat attributes, and preserve dump state in callback arguments.

## Dependencies

- TIPC internals: `core.h`, `name_table.h`, `node.h`, `link.h`, `name_distr.h`, `bcast.h`, `group.h`, `netlink.h`, and `trace.h`.
- Kernel networking: sockets, `proto_ops`, `struct sock`, SKB queues, rhashtable, generic netlink, timers, wait queues, polling, ioctls, and RCU.
- Sysctl receive memory defaults come from `sysctl_tipc_rmem`; trace filtering uses symbols declared in `trace.h`.

## Integration Points

- AF_TIPC registration connects this file to the kernel socket API.
- Name publication and withdrawal integrate with the name table through `tipc_sk_publish()` and `tipc_sk_withdraw()`.
- Message transmission integrates with node/link/broadcast/group helpers such as node xmit, multicast lookup, and group membership.
- Topology and diagnostics use `tipc_sk_bind()`, `tsk_set_importance()`, `tipc_sk_rcv()`, and netlink dump helpers from other TIPC files.
- Tracepoints call `tipc_sk_dump()`, `tipc_sock_get_portid()`, and overlimit helpers to produce socket-specific trace records.

## Risks

- Socket state transitions are spread across send, receive, shutdown, timer, and accept paths; missed locking or state checks can create invalid peer handling.
- Flow-control arithmetic depends on SKB truesize, duplicate backlog accounting, and advertised block sizing; mistakes can cause either drops under load or unbounded queue growth.
- Multicast receive clones packets per destination and must manage SKB references carefully.
- Rhashtable iteration for netlink intentionally drops and reacquires locks; dump consistency depends on reference counting and callback state.
- Release paths combine socket locking, RCU, timers, name withdrawal, and queue purging, so cleanup ordering is important.

## Test/Build Signals

- Build requires AF_TIPC support and the referenced TIPC subsystems.
- Runtime signals include AF_TIPC socket creation, bind/unbind, connect/accept, stream/packet/datagram send/receive, multicast/group delivery, shutdown rejection behavior, and socketpair setup.
- Netlink socket and publication dumps should show port ids, states, publications, queue counters, and group diagnostics.
- Tracepoints such as `tipc_sk_create`, `tipc_sk_sendmsg`, `tipc_sk_filter_rcv`, `tipc_sk_release`, and overlimit events exercise dump helpers and sysctl trace filtering.
