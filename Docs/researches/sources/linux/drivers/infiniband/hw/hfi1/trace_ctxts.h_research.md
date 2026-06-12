# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_ctxts.h

## Purpose

`trace_ctxts.h` declares tracepoints for HFI1 user/context data and receive-side context distribution. It captures user context DMA/ring information, context information returned to users, and a receive-side mapping histogram.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_ctxts` names this trace family.
- `TRACE_EVENT(hfi1_uctxtdata)` records device name, context/subcontext, PIO credits and free counter, PIO base, receive header queue count/DMA, eager buffer count/DMA, and subcontext count.
- `TRACE_EVENT(hfi1_ctxt_info)` records context/subcontext plus eager TID count, eager buffer size, receive header queue count/entry size, and SDMA ring size from `struct hfi1_ctxt_info`.
- `hfi1_trace_print_rsm_hist()` is declared for formatting context histogram state.
- `TRACE_EVENT(ctxt_rsm_hist)` records a context id and prints the histogram string from `trace.c`.

## Control Flow

Each trace event captures fields in `TP_fast_assign` from the supplied context structures and formats them in `TP_printk`. `ctxt_rsm_hist` is different: it stores only the context id and delegates stateful formatting to `hfi1_trace_print_rsm_hist()`.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `DD_DEV_ENTRY()` and `DD_DEV_ASSIGN()` device-name trace helpers.
- Uses HFI1 context helpers and fields such as `get_hdrq_cnt()`, send context credits, `hw_free`, receive header/eager DMA addresses, and `struct hfi1_ctxt_info` members.
- Depends on `trace.c` for `hfi1_trace_print_rsm_hist()`.

## Integration Points

- Context initialization, user context setup, and ioctl/context-info paths can emit these tracepoints to inspect context resource assignment.
- Receive-side scaling or mapping paths can emit `ctxt_rsm_hist` to observe packet distribution across contexts.
- The file is included by `trace.h` and instantiated by `trace.c`.

## Risks

- `hfi1_uctxtdata` dereferences nested context/send-context fields, so callers must only trace fully initialized contexts.
- The event assumes `uctxt->egrbufs.rcvtids[0]` is valid when tracing eager buffer DMA.
- Histogram formatting is stateful and uses atomics in `trace.c`; traces are diagnostic, not a precise synchronized accounting interface.

## Test/Build Signals

- Build signals include valid `struct hfi1_ctxtdata` and `struct hfi1_ctxt_info` field names and available device trace helper macros.
- Runtime signals include coherent context/subcontext identifiers, nonzero queue and DMA values after context setup, and histogram output that increments packet counts over repeated events.
