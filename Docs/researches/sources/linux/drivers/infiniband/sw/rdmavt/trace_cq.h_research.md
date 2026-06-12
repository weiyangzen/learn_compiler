# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_cq.h

## Purpose
`trace_cq.h` declares RDMAVT completion queue trace events for CQ creation and CQ entry movement into or out of the CQ.

## Important APIs/Data Structures
The file defines symbolic WC opcode formatting, `rvt_cq_template`, and `rvt_cq_entry_template`. Events are `rvt_create_cq`, `rvt_cq_enter`, and `rvt_cq_poll`. They record `struct rvt_cq`, `struct ib_cq_init_attr`, `struct ib_wc`, CQ mmap presence, CQE counts, completion vectors, WR ID, WC status/opcode, QPN, byte length, flags, and immediate data.

## Control Flow
Trace control flow is declarative. `DEFINE_EVENT` reuses event classes to produce specific tracepoints. Runtime users call generated `trace_rvt_create_cq`, `trace_rvt_cq_enter`, and `trace_rvt_cq_poll` from CQ code.

## Dependencies
It depends on Linux tracepoint headers, RDMA verbs types, `<rdma/rdmavt_cq.h>`, shared `RDI_DEV_ENTRY`/`RDI_DEV_ASSIGN` macros from `trace.h`, and endian helpers for immediate data formatting.

## Integration Points
CQ implementation files call these tracepoints to observe creation and completion flow. The file sets `TRACE_SYSTEM rvt_cq` and includes `<trace/define_trace.h>` with `TRACE_INCLUDE_FILE trace_cq`.

## Risks
Trace field access assumes `wc->qp` is valid for CQ entries. Format stability matters for users consuming trace output. Any change to `struct ib_wc` semantics or opcode names must be reflected in symbolic printing.

## Test/Build Signals
Build success validates tracepoint generation. Runtime signals include visible `rvt_cq:create_cq`, `rvt_cq:cq_enter`, and `rvt_cq:cq_poll` events when creating CQs, posting completions, and polling them.
