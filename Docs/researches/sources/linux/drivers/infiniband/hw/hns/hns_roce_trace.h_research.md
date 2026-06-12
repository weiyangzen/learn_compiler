# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_trace.h

## Purpose

`hns_roce_trace.h` defines Linux tracepoints for HNS RoCE debugging. It exposes structured trace events for software flush heads, SQ/RQ/SRQ WQE contents, asynchronous event queue entries, MR state, buffer attributes, and command queue requests/responses.

## Important APIs/Data Structures

- `TRACE_SYSTEM hns_roce` names the tracepoint subsystem.
- `flush_head_template` is used by `hns_sq_flush_cqe` and `hns_rq_flush_cqe`.
- `wqe_template` is used by `hns_sq_wqe`, `hns_rq_wqe`, and `hns_srq_wqe`.
- `TRACE_EVENT(hns_ae_info)` records event type and raw AEQE words.
- `TRACE_EVENT(hns_mr)` records MR IOVA, size, key, PD, PBL hop count, page count, type, and enabled status.
- `TRACE_EVENT(hns_buf_attr)` records MTR buffer layout and region hop counts.
- `cmdq` event class is used by `hns_cmdq_req` and `hns_cmdq_resp`.
- Constants `MAX_SGE_PER_WQE` and `MAX_WQE_SIZE` bound traced WQE payload size.

## Control Flow

Trace events are passive definitions consumed by call sites in other HNS files. Each event declares input arguments, trace-entry fields, assignment logic, and formatted output. WQE and AEQE events copy little-endian device words into CPU-endian arrays before printing. The file ends by setting `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH`, then including `<trace/define_trace.h>` so the tracepoint definitions can be instantiated.

## Dependencies

The trace header depends on Linux tracepoint infrastructure, string-choice helpers, and HNS device/hardware definitions for structures such as `hns_roce_mr`, `hns_roce_buf_attr`, `hns_roce_cmq_desc`, and constants such as `HNS_ROCE_SGE_SIZE` and `HNS_ROCE_V3_EQE_SIZE`.

## Integration Points

`hns_roce_mr.c` calls `trace_hns_mr()` and `trace_hns_buf_attr()` during MR/MTR setup. Command and WQE paths in the broader HNS driver can include this header to emit command queue and WQE traces. The tracepoints integrate with ftrace/perf/tracefs under the `hns_roce` trace system.

## Risks

- WQE tracing copies `len / sizeof(__le32)` words into a fixed array sized for `MAX_WQE_SIZE`; callers must not pass lengths beyond that bound.
- Trace payloads include raw WQE, AEQE, and command data, which can be large and sensitive in debug logs.
- Trace format strings become ABI-like for tooling that parses trace output.
- Structure field changes in HNS hardware headers must be reflected in assignment and print logic.

## Test/Build Signals

Build signals include successful tracepoint generation with `trace/define_trace.h` and no duplicate-definition issues under multi-include use. Runtime signals include enabling `hns_roce:*` tracepoints in tracefs, observing MR/MTR and command events during resource creation, and confirming WQE/AEQE arrays print bounded CPU-endian words without trace buffer warnings.
