# Research: sources/linux/drivers/usb/cdns3/cdnsp-trace.h

## Purpose
This header defines ftrace tracepoints for the Cadence CDNSP gadget-side driver. It is diagnostic infrastructure rather than controller logic: callers in the CDNSP gadget, ring, memory, and endpoint code can emit structured trace events for endpoint state, TRBs, requests, context contents, rings, ports, control requests, bounce buffers, and stream allocation.

## Important APIs/Data Structures
The public API is the generated `trace_cdnsp_*` family created by `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT`. Event classes cover `struct cdnsp_ep`, `struct cdnsp_request`, `struct cdnsp_ring`, `struct cdnsp_dequeue_state`, `struct cdnsp_ep_ctx`, `struct cdnsp_slot_ctx`, and `struct cdnsp_device`. The header depends on CDNSP decoder helpers such as `cdnsp_decode_trb`, `cdnsp_decode_ep_context`, `cdnsp_decode_slot_context`, `cdnsp_decode_portsc`, and `cdnsp_ring_type_string` to turn hardware fields into readable trace output.

## Control Flow
The file is included by CDNSP code where tracepoints are called and, through `TRACE_INCLUDE_FILE` plus `trace/define_trace.h`, participates in tracepoint definition generation. Most event classes copy key fields from driver objects into trace buffers during `TP_fast_assign`, then format them in `TP_printk`. No runtime decisions are made here except field extraction and formatting.

## Dependencies
It includes `<linux/tracepoint.h>`, `cdnsp-gadget.h`, and `cdnsp-debug.h`. It relies on Linux tracing macros, USB helper `usb_decode_ctrl`, endian conversion helpers, DMA address printing, and the CDNSP ring/context object layouts.

## Integration Points
The trace system name is `cdnsp-dev` with variable name `cdnsp_dev`. The include path/file settings at the end must match the source layout and `cdnsp-trace.c` that creates tracepoints. This file is integrated indirectly into the build by the CDNSP trace translation unit and by any code calling `trace_cdnsp_*`.

## Risks
Tracepoint field extraction assumes pointers are valid and internal objects are initialized; tracing a partially built ring or endpoint could dereference nested members such as `ring->enq_seg` or `pep->stream_info`. Format strings expose raw kernel pointers and DMA addresses to tracing consumers, which is expected for debug builds but sensitive. Any change to CDNSP structures or decoder signatures must be mirrored here or compilation fails.

## Test/Build Signals
Build signals include successful compilation of the CDNSP gadget trace object and absence of trace macro generation errors. Runtime signals are visible in ftrace/perf trace output under `cdnsp-dev:*`, especially TRB decode events during request queueing and completion. Because this file is diagnostic, functional testing should confirm that enabling tracepoints does not change transfer behavior.
