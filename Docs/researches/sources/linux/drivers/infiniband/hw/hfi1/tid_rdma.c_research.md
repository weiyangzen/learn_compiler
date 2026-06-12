# Research: sources/linux/drivers/infiniband/hw/hfi1/tid_rdma.c

## Purpose

`tid_rdma.c` implements HFI1 TID RDMA acceleration for RC queue pairs. It upgrades qualifying page-aligned RDMA READ and WRITE work requests into TID RDMA protocol operations, manages expected-receive TID hardware resources, drives READ/WRITE request and response state machines, handles KDETH sequence/generation faults, and schedules the dedicated TID send path.

The file is split into protocol negotiation, QP private setup/cleanup, receive-array and flow allocation, TID RDMA READ handling, TID RDMA WRITE handling, ACK/NAK/RESYNC handling, timers, and send scheduling.

## Important APIs/Data Structures

- OPFN negotiation APIs: `tid_rdma_opfn_init()`, `tid_rdma_conn_req()`, `tid_rdma_conn_reply()`, `tid_rdma_conn_resp()`, and `tid_rdma_conn_error()` encode/decode peer TID RDMA parameters into a 64-bit OPFN payload and install the remote parameters under RCU.
- QP setup APIs: `hfi1_qp_priv_init()` initializes `struct hfi1_qp_priv` TID fields, work items, timers, per-WQE private state, and ACK-entry private state. `hfi1_qp_priv_tid_free()` unwinds those allocations.
- Expected receive APIs: `hfi1_kern_exp_rcv_init()`, `hfi1_kern_exp_rcv_setup()`, `hfi1_kern_exp_rcv_clear()`, `hfi1_kern_exp_rcv_clear_all()`, and `__trdma_clean_swqe()` allocate, program, and clear TID receive resources.
- Hardware flow APIs: `hfi1_kern_setup_hw_flow()`, `hfi1_kern_clear_hw_flow()`, and `hfi1_kern_init_ctxt_generations()` reserve context flow table entries, program generation values, and recycle flow state.
- READ packet APIs: `hfi1_build_tid_rdma_read_req()`, `hfi1_build_tid_rdma_read_packet()`, `hfi1_rc_rcv_tid_rdma_read_req()`, `hfi1_build_tid_rdma_read_resp()`, and `hfi1_rc_rcv_tid_rdma_read_resp()`.
- WRITE packet APIs: `hfi1_build_tid_rdma_write_req()`, `hfi1_rc_rcv_tid_rdma_write_req()`, `hfi1_build_tid_rdma_write_resp()`, `hfi1_rc_rcv_tid_rdma_write_resp()`, `hfi1_build_tid_rdma_packet()`, and `hfi1_rc_rcv_tid_rdma_write_data()`.
- Reliability APIs: `hfi1_build_tid_rdma_write_ack()`, `hfi1_rc_rcv_tid_rdma_ack()`, `hfi1_build_tid_rdma_resync()`, `hfi1_rc_rcv_tid_rdma_resync()`, `hfi1_tid_rdma_restart_req()`, and `hfi1_handle_kdeth_eflags()`.
- Send scheduling APIs: `hfi1_make_tid_rdma_pkt()`, `_hfi1_do_tid_send()`, `hfi1_schedule_tid_send()`, and `hfi1_tid_rdma_ack_interlock()`.
- Core data comes from `tid_rdma.h`: `struct tid_rdma_request`, `struct tid_rdma_flow`, `struct tid_rdma_pageset`, `struct kern_tid_node`, `struct flow_state`, `struct tid_flow_state`, and the `enum tid_rdma_req_state` state values.

## Control Flow

During QP setup, `hfi1_qp_priv_init()` binds the QP to a receive context, initializes TID state and timers, allocates page arrays, attaches `hfi1_swqe_priv` to send WQEs, and attaches `hfi1_ack_priv` to ACK queue entries. OPFN negotiation fills `priv->tid_rdma.local`, then `tid_rdma_conn_reply()` decodes peer parameters, computes timeout/packet-shift values, and RCU-publishes `priv->tid_rdma.remote`.

`setup_tid_rdma_wqe()` converts eligible RDMA READ/WRITE WQEs after local checks: TID RDMA is skipped for loopback LID, non-9B headers, missing remote parameters, insufficient length, or misaligned addresses/SGEs. Converted READs use `IB_WR_TID_RDMA_READ`; converted WRITEs use `IB_WR_TID_RDMA_WRITE`.

Expected receive setup starts with `hfi1_kern_exp_rcv_setup()`. It checks circular-flow capacity, derives page sets from the SGE, maps them for DMA, waits for rcv-array space if needed, allocates TID group entries, programs the receive array, and stamps the software flow state with generation, flow PSNs, and packet counts. Clearing is FIFO through `hfi1_kern_exp_rcv_clear()`, which unprograms groups, unmaps DMA, advances `clear_tail`, and wakes waiters.

TID RDMA READ requester flow: `hfi1_build_tid_rdma_read_req()` allocates a hardware flow and receive TIDs for a segment, manages sync points near the KDETH PSN wrap boundary, and calls `hfi1_build_tid_rdma_read_packet()` to send a READ request carrying TID entries. The responder accepts the request in `hfi1_rc_rcv_tid_rdma_read_req()`, validates access and payload TID entries, queues an ACK entry, and later sends data via `hfi1_build_tid_rdma_read_resp()`. The requester handles responses in `hfi1_rc_rcv_tid_rdma_read_resp()`, performs PSN/FECN checks, clears TID resources, completes segments, and clears the hardware flow at sync or completion boundaries.

TID RDMA WRITE requester flow: `hfi1_build_tid_rdma_write_req()` sends a WRITE request and waits for a WRITE response. The responder receives it in `hfi1_rc_rcv_tid_rdma_write_req()`, validates access, initializes the ACK-entry request, and calls `hfi1_tid_write_alloc_resources()` to allocate receive resources for one or more segments. `hfi1_build_tid_rdma_write_resp()` sends TID entries back. The requester receives them in `hfi1_rc_rcv_tid_rdma_write_resp()`, validates the TID-entry payload, advances segment state, and schedules `hfi1_make_tid_rdma_pkt()` to emit WRITE DATA packets through `hfi1_build_tid_rdma_packet()`. The responder receives WRITE DATA in `hfi1_rc_rcv_tid_rdma_write_data()`, clears segment resources on last-packet receipt, coalesces ACK state, schedules further responses, and sends TID ACKs through `make_tid_rdma_ack()`.

KDETH error handling flows through `hfi1_handle_kdeth_eflags()`. READ response errors go to `handle_read_kdeth_eflags()`, while WRITE data errors inspect the active ACK-entry request. Sequence errors can switch to software PSN checking using `HFI1_R_TID_SW_PSN`, trigger NAKs, or restart requests. RESYNC is used when retry timers expire or generation/sequence recovery is needed; `hfi1_rc_rcv_tid_rdma_resync()` reprograms generation state and resets outstanding flow PSN ranges.

The dedicated TID send path is driven by `_hfi1_do_tid_send()` and `hfi1_do_tid_send()`. It arbitrates with the normal RC send engine, sends pending TID ACKs first, builds WRITE DATA or RESYNC packets according to `priv->s_state`, and uses iowait flags to resume when transmit resources are unavailable.

## Dependencies

- Includes local HFI1/RDMA driver headers: `hfi.h`, `qp.h`, `rc.h`, `verbs.h`, `tid_rdma.h`, `exp_rcv.h`, and `trace.h`.
- Relies on rdmavt objects and helpers: `struct rvt_qp`, `struct rvt_swqe`, `struct rvt_ack_entry`, SGE helpers, QP refcounting, ACK processing, RNR timeout conversion, PSN math, and QP error/completion paths.
- Relies on HFI1 device/context structures and hardware helpers for receive contexts, TID groups, receive-array programming, flow table CSR access, jkey programming, PIO/SDMA send, ECN processing, and iowait scheduling.
- Uses Linux kernel primitives: spinlocks, timers, workqueues, RCU pointers, DMA mapping, linked lists, atomics, page helpers, and circular-buffer macros.
- Emits detailed tracepoints through the included trace infrastructure, especially TID, RC, TX, RX, and debug trace events visible through `trace.h`.

## Integration Points

- OPFN negotiation integrates with QP connection setup and determines whether later WQEs may be converted.
- The normal RC send path calls TID builders for converted WQEs and hands progress to the TID send path when the second leg is needed.
- The normal RC receive path dispatches TID RDMA opcodes to the receive handlers in this file.
- Expected-receive resource management integrates with the receive context's `flow_queue`, `rarr_queue`, TID group lists, and hardware flow table.
- ACK queue entries are extended with TID-private state so TID WRITE requests, unlike normal RDMA WRITEs, can produce responses and later ACKs.
- `hfi1_handle_kdeth_eflags()` integrates with low-level receive error handling for packets delivered with KDETH/TID faults.
- Timers integrate with QP fatal error reporting and retry/RESYNC policy.

## Risks

- The file has dense shared state across requester, responder, normal RC, and TID send paths. Incorrect lock ordering between `qp->s_lock`, `qp->r_lock`, and `rcd->exp_lock` can deadlock or corrupt queues.
- Circular-buffer cursors (`setup_head`, `clear_tail`, `flow_idx`, `acked_tail`) are central to correctness. Off-by-one errors can leak TIDs, overwrite live flow state, or ACK the wrong segment.
- RCU-protected remote parameters are dereferenced in packet builders; missing negotiation or stale lifetime handling can produce invalid headers.
- DMA mapping and receive-array programming must be unwound exactly once. Partial allocation failure paths and retry paths are high risk.
- PSN/generation wrap handling reserves the last KDETH PSN for RESYNC. Mistakes around sync points can cause persistent sequence errors.
- FECN/eager fallback copies payload through software while expected receive may still be active, so length and PSN checks are critical.
- Timer handlers can force QP fatal paths; false positives or stale timer flags can cause unnecessary QP teardown.

## Test/Build Signals

- Build signals: this file depends on tracepoint prototypes and TID structs from the paired headers; compile coverage should catch missing trace event names, wrong packet header fields, and signature drift against `tid_rdma.h`.
- Runtime signals: tracepoints such as `trace_hfi1_tid_req_*`, `trace_hfi1_tid_flow_*`, `trace_hfi1_rsp_*`, `trace_hfi1_sender_*`, and timeout messages are the primary diagnostics for flow setup, ACK/NAK, RESYNC, and retry paths.
- Functional signals should cover OPFN enable/disable, READ and WRITE conversion thresholds, unaligned SGE fallback, resource exhaustion leading to queue/RNR behavior, KDETH sequence errors, RESYNC retry, FECN eager fallback, and QP reset cleanup.
- Stress signals should watch for leaked TID groups, stuck `HFI1_S_WAIT_TID_SPACE`, unbalanced QP references from wait queues, lingering retry/reap timers, and `n_tidwait` growth.
