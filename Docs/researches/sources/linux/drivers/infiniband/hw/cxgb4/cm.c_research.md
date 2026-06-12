# Research: sources/linux/drivers/infiniband/hw/cxgb4/cm.c

## Purpose

`cm.c` implements the iw_cxgb4 connection manager. It translates iWARP CM operations into Chelsio T4/T5/T6 offload work requests and CPL handlers, manages active and passive TCP/MPA setup, drives endpoint state transitions, handles peer close/abort/terminate events, and serializes CM processing through a private ordered workqueue.

The file owns the endpoint lifecycle for `struct c4iw_ep` and `struct c4iw_listen_ep`: allocation, TID/STID/ATID insertion, route/L2T selection, MPA request/reply accumulation, ULP upcalls, close/abort sequencing, timeout handling, and the exported `c4iw_connect`, `c4iw_create_listen`, `c4iw_destroy_listen`, `c4iw_accept_cr`, `c4iw_reject_cr`, and `c4iw_ep_disconnect` entry points.

## Important APIs/Data Structures

- Module parameters tune connection behavior: congestion/ECN/delayed ACK, `c4iw_max_read_depth`, TCP timestamp/SACK/window scaling, MPA revision, CRC/marker support, peer-to-peer RTR type, endpoint timeout, and send/receive windows.
- `struct c4iw_ep_common` is the shared endpoint base from `iw_cxgb4.h`; this file uses its CM ID, QP, device pointer, state, kref, mutex, preallocated skb list, addresses, WR wait object, flags, and history bits.
- `struct c4iw_ep` stores active/passive connection state: ATID/HWTID, sequence numbers, route/L2T data, MPA attributes and buffered MPA packet, negotiated IRD/ORD, queues, windows, retry state, and cached SRQ/abort state.
- `struct c4iw_listen_ep` stores a listening STID and backlog.
- `work_handlers[]` maps deferred CPL/fake-CPL opcodes to CM worker handlers; `c4iw_handlers[]` maps immediate ULD RX opcodes either to `sched`, `set_tcb_rpl`, `fw6_msg`, or `peer_abort_intr`.
- `rxq`, `skb_work`, `workq`, `timeout_list`, and `timeout_lock` form the event serialization mechanism.
- `c4iw_ofld_send()` is the common offload transmit wrapper; it sends through `cxgb4_ofld_send()` and frees the skb on immediate transmit failure.

## Control Flow

Active open starts in `c4iw_connect()`. It validates IRD/ORD, allocates and initializes an endpoint, references the CM ID and QP, allocates an ATID, stores the endpoint in `dev->atids`, copies addresses, resolves IPv4 or IPv6 routes, imports route/L2T metadata into the endpoint, enters `CONNECTING`, and sends the active open. Firmware replies are delivered through `c4iw_handlers[]` into the ordered workqueue. `act_open_rpl()` handles retry/failure paths, while `act_establish()` converts the ATID into a HWTID, inserts the endpoint into `dev->hwtids`, frees the ATID, sends flow-control setup, and transmits the MPA request.

Passive listen starts in `c4iw_create_listen()`. It allocates a listen endpoint, references the CM ID, allocates an STID or server-filter TID, inserts it into `dev->stids`, enters `LISTEN`, and creates an IPv4 or IPv6 server. Incoming SYN/offload events reach `pass_accept_req()` or the firmware-offload `rx_pkt()` path, allocate/pass a child endpoint, and start MPA request processing. `process_mpa_request()` validates and accumulates MPA request bytes, negotiates MPA attributes/IRD/ORD, enters `MPA_REQ_RCVD`, and raises `IW_CM_EVENT_CONNECT_REQUEST`. The ULP completes the path with `c4iw_accept_cr()` or `c4iw_reject_cr()`.

MPA reply handling for active connections is in `process_mpa_reply()`. It accumulates stream data, validates MPA revision/key/private-data size, handles reject frames, stops the MPA timer, negotiates enhanced MPA v2 parameters, adjusts IRD/ORD under relaxed negotiation rules, moves the QP to RTS with `c4iw_modify_qp()`, optionally sends TERM on RTR/IRD mismatch, and raises `IW_CM_EVENT_CONNECT_REPLY`.

Streaming CPL data is handled by `rx_data()`. It updates RX credits, advances receive sequence accounting, dispatches to MPA request/reply processing in setup states, or treats data in `FPDU_MODE` as unexpected streaming data and terminates the QP.

Close and abort paths are state-machine driven. `peer_close()`, `peer_abort()`, `close_con_rpl()`, `abort_rpl()`, `terminate()`, and `c4iw_ep_disconnect()` coordinate ULP upcalls, QP state changes, close/abort CPLs, TID release, and endpoint dereferences. `process_timeout()` converts endpoint timer expiry into connect reply timeout, close timeout, or abort as appropriate.

## Dependencies

This file depends on Linux networking primitives (`sk_buff`, routes, neighbours, IPv4/IPv6 socket addresses, timers, workqueues), RDMA/iWARP CM interfaces (`iw_cm_id`, `iw_cm_event`), Chelsio low-level APIs (`cxgb4_*`, L2T, TID allocation, server creation/removal, CLIP handling), and local iw_cxgb4/t4 declarations from `iw_cxgb4.h` and `t4.h`.

It calls QP and CQ functions declared in the shared header, especially `c4iw_modify_qp()`, `c4iw_qp_add_ref()`, `c4iw_qp_rem_ref()`, `c4iw_flush_srqidx()`, `get_qhp()`, and resource xarray helpers.

## Integration Points

- `device.c` calls `c4iw_cm_init()` at module initialization, `c4iw_cm_term()` at exit, and dispatches ULD RX packets via `c4iw_handlers[]`.
- RDMA CM/users call exported operations through the device method table in other driver code: connect, listen create/destroy, accept, reject, and disconnect.
- QP state is integrated through `c4iw_modify_qp()` and endpoint-QP references; successful MPA negotiation binds the LLP stream handle and moves QPs to RTS.
- Firmware/CPL integration is through `c4iw_ofld_send()`, `cxgb4_ofld_send()`, TID/STID/ATID tables, and FW6/WR completion wakeups using `struct c4iw_wr_wait`.
- Endpoint lookup uses `dev->hwtids`, `dev->atids`, and `dev->stids` xarrays.

## Risks

- Endpoint lifetime is complex: CM IDs, QPs, TIDs, timers, queued skbs, and workqueue callbacks all carry references. Missing a dereference or dereferencing after state changes can leak or free active endpoints.
- State transitions depend on mutex ordering, timeout races, and fake-CPL cleanup events. `stop_ep_timer()` returning that a timeout already fired intentionally changes later handling.
- MPA parsing uses an accumulation buffer and strict length checks; mistakes around private-data size or MPA v1/v2 layout can create protocol failures.
- Active-open retry and negative-advice paths depend on firmware status interpretation and can regress connection setup under resource pressure.
- Error paths must release ATIDs/STIDs/TIDs, routes, L2T entries, CLIP addresses, preallocated skbs, and QP/CM references in the right order.
- `process_work()` frees the skb only when a handler returns zero; nonzero return paths must intentionally own the skb.

## Test/Build Signals

- Build coverage should compile the iw_cxgb4 module with IPv4 and IPv6 paths enabled and catch handler-table prototype mismatches.
- Runtime smoke signals are successful active `c4iw_connect()`, passive listen/accept/reject, IPv6 listen with CLIP acquire/release, MPA v1 fallback, MPA v2 enhanced negotiation, and peer-to-peer RTR mismatch/TERM behavior.
- Error-path tests should cover route lookup failure, L2T allocation failure, ATID/STID exhaustion, MPA timeout, private-data oversize, peer abort during connect, close timeout, and fatal adapter state.
- Useful instrumentation is already present through `pr_debug`, endpoint history bits, and error logs for MPA/protocol and firmware-status failures.
