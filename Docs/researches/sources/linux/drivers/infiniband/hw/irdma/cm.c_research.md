# Research: sources/linux/drivers/infiniband/hw/irdma/cm.c

## Purpose
`cm.c` implements IRDMA's iWARP connection manager. It handles active and passive TCP-style connection setup over the ILQ path, MPA request/reply/reject negotiation, retransmit and close timers, listener and connection-node lifecycle, QP offload handoff, disconnect/reset events, address/ARP/VLAN resolution, qhash/APBVT programming, and interface-up/down reactions.

## Important APIs/Data Structures
Externally visible functions include `irdma_accept()`, `irdma_reject()`, `irdma_connect()`, `irdma_create_listen()`, `irdma_destroy_listen()`, `irdma_receive_ilq()`, `irdma_schedule_cm_timer()`, `irdma_send_ack()`, `irdma_rem_ref_cm_node()`, `irdma_add_conn_est_qh()`, `irdma_setup_cm_core()`, `irdma_cleanup_cm_core()`, `irdma_cm_disconn()`, `irdma_free_lsmm_rsrc()`, `irdma_cm_teardown_connections()`, and `irdma_if_notify()`.

Core structures come from `cm.h`: `struct irdma_cm_core`, `struct irdma_cm_node`, `struct irdma_cm_listener`, `struct irdma_timer_entry`, `struct irdma_cm_tcp_context`, `struct irdma_cm_info`, and `struct irdma_cm_event`. The implementation also works with `struct irdma_qp`, `struct irdma_puda_buf`, `struct iw_cm_id`, `struct iw_cm_conn_param`, TCP/IP headers, and firmware QP context structures.

## Control Flow
Active open starts in `irdma_connect()`: it extracts IPv4/IPv6 addresses and ports from `iw_cm_id`, computes VLAN/user priority, creates a CM node, creates an AH/qhash/APBVT entry, attaches the QP and CM ID, then sends a SYN. Incoming ILQ packets enter `irdma_receive_ilq()`, which parses VLAN/IP/TCP metadata, finds or creates the relevant listener/node, and calls `irdma_process_pkt()`. SYN, SYN+ACK, ACK, FIN, RST, and MPA payloads are dispatched to state-specific handlers.

Passive open starts with `irdma_create_listen()`, which creates a listener, programs qhash for wildcard or specific addresses, and adds APBVT state. A received SYN creates or reuses a CM node, handles TCP options, creates an AH, moves to `SYN_RCVD`, and waits for ACK/MPA. MPA data is parsed by `irdma_parse_mpa()`, and events are queued to an ordered workqueue through `irdma_create_event()`/`irdma_cm_post_event()`. `irdma_accept()` builds an MPA reply, registers LSMM memory, posts the first iWARP send, initializes offload context, moves the QP to RTS, and emits an established event. `irdma_reject()` sends MPA reject or reset.

Timers are scheduled by `irdma_schedule_cm_timer()`. `irdma_cm_timer_tick()` collects nodes with pending close/retransmit work, resends buffers while retry counts remain, handles timeout expiration, and schedules the next timer deadline. Disconnects are funneled through `irdma_cm_disconn()` and a cleanup workqueue, which sends iw_cm disconnect/close events and closes the CM node.

## Dependencies
The file depends on `cm.h`, the rest of the IRDMA driver for QP, PUDA, ARP, qhash, QoS, work scheduler, verbs, and hardware context helpers, RDMA iw_cm APIs, kernel TCP/IP/vlan/neighbor routing APIs, timer/workqueue/list/RCU/refcount primitives, and tracepoints. It is compiled into `irdma.o` by the local Makefile.

## Integration Points
The CM core is initialized by device setup through `irdma_setup_cm_core()` and torn down through `irdma_cleanup_cm_core()`. Verbs or iw_cm callbacks call `connect`, `accept`, `reject`, and listen operations. The PUDA ILQ receive path calls `irdma_receive_ilq()`. QP state transitions and offload context are handed to `irdma_modify_qp()`, `irdma_sc_qp_setctx()`, `irdma_sc_send_lsmm()`, and `irdma_sc_send_rtt()`. Interface notifications call `irdma_if_notify()` to adjust qhash and tear down affected connections.

## Risks
This file is highly stateful and concurrency-sensitive. CM node lifetime is protected by refcounts plus RCU hash removal; listener lifetime uses refcounts and child-list state; timer entries share node fields protected partly by `retrans_list_lock` and `cm_core->ht_lock`. State-machine mistakes can leak qhash/APBVT/AH resources or send duplicate/late iw_cm events. Packet parsing must validate TCP sequence/ACK numbers, option lengths, MPA private-data lengths, and IPv6 availability. Timeout and reset paths can race QP destruction and interface-down teardown.

## Test/Build Signals
Build signals are successful compilation of `cm.o` with all trace, PUDA, qhash, ARP, and QP symbols resolved. Runtime signals include active connect reaching `IW_CM_EVENT_CONNECT_REPLY`, passive listen producing `IW_CM_EVENT_CONNECT_REQUEST`, accept reaching RTS and `IW_CM_EVENT_ESTABLISHED`, reject returning `-ECONNREFUSED` to active side, retransmit timers firing and stopping, FIN/RST producing disconnect/close events, IPv4/IPv6 and VLAN paths resolving ARP/qhash correctly, and interface down tearing down only matching connections unless full disconnect is requested.
