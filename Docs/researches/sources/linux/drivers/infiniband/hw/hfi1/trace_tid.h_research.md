# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_tid.h

## Purpose

`trace_tid.h` defines the `hfi1_tid` ftrace event set for HFI1 expected receive and TID RDMA behavior. It does not implement transport behavior directly; it exposes structured tracepoints that let developers observe TID entry programming, OPFN negotiation, TID flow construction, requester/responder state, SGE state, TID write/read sequencing, ACKs, and KDETH error handling.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_tid` binds all events in this header to the `hfi1_tid` trace subsystem.
- `hfi1_trace_get_tid_ctrl()`, `hfi1_trace_get_tid_len()`, and `hfi1_trace_get_tid_idx()` are helper declarations used by trace assignments to decode packed TID entries.
- `hfi1_exp_tid_reg_unreg` is a shared event class for `hfi1_exp_tid_reg` and `hfi1_exp_tid_unreg`, recording context, subcontext, receive-array entry, page count, virtual/physical address, and DMA address.
- TID RDMA trace classes cover `struct rvt_qp`, `struct tid_rdma_flow`, `struct tid_rdma_request`, `struct tid_rdma_params`, and TID resource bookkeeping such as group base/map/used counts.
- Print-format macros such as `OPFN_PARAM_PRN`, `TID_FLOW_PRN`, `RSP_INFO_PRN`, `SENDER_INFO_PRN`, `TID_REQ_PRN`, and `KDETH_EFLAGS_ERR_PRN` keep the long state dumps consistent across event definitions.

## Control Flow

This header is included by the driver trace aggregation path and compiled through the Linux tracepoint machinery. Runtime call sites in the TID RDMA and expected receive code invoke generated functions such as `trace_hfi1_exp_tid_reg()`, `trace_hfi1_exp_tid_inval()`, `trace_hfi1_tid_flow_*()`, and `trace_hfi1_tid_rdma_request_*()`. Each event copies fields from the passed QP, flow, request, or TID entry into a trace record in `TP_fast_assign`, then renders it through `TP_printk`.

The event catalog is organized by subsystem state: expected TID register/unregister/invalidate events appear first, then OPFN connection state and parameters, generic message events, flow/page/pageset events, TID node and entry events, responder and sender QP snapshots, read and write sender/responder snapshots, receive error diagnostics, SGE snapshots, TID ACKs, and KDETH error decoding.

## Dependencies

The header depends on Linux tracepoint APIs, `trace_seq`, and HFI1/RDMA structures from `hfi.h`, `verbs.h`, and TID RDMA headers transitively. Many assignments dereference `qp->priv` as `struct hfi1_qp_priv`, use `dd_from_ibdev()`, and rely on inline helpers such as `full_flow_psn()`. The generated trace include footer uses `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace_tid`.

## Integration Points

Expected receive setup and teardown call the register/unregister/invalidate events when receive-array entries are programmed or cleared. TID RDMA request construction, receive processing, retry/timeout handling, ACK handling, and OPFN negotiation call the flow/request/state events to correlate wire PSNs with driver state machines. The tracepoints are compiled into the kernel trace framework and can be enabled through ftrace/perf without changing the data path.

## Risks

Trace events read live QP/private structures, so stale or partially initialized fields can produce misleading diagnostics if call sites do not hold the expected locks. The header encodes a large amount of transport-specific field knowledge; layout changes in `struct hfi1_qp_priv`, `struct tid_rdma_flow`, or packed TID fields must update the trace assignments in step. Because tracepoint arguments can include pointers to QP and flow objects, event call sites must not pass objects whose lifetime is not protected.

## Test/Build Signals

Build validation comes from compiling HFI1 with tracing enabled and ensuring tracepoint generation succeeds. Runtime signals are successful enablement of `hfi1_tid:*` events and coherent records during expected receive registration, invalidation, TID RDMA read/write traffic, and OPFN negotiation. There are no standalone unit tests in this file; failures generally appear as compile errors from stale field names or runtime tracing gaps.
