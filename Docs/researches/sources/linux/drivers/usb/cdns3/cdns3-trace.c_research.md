# Research: sources/linux/drivers/usb/cdns3/cdns3-trace.c

## Purpose
This file instantiates the Cadence CDNS3 tracepoints declared in the local trace header. It is the single compilation unit that defines tracepoint storage for gadget-side diagnostics.

## Important APIs and Data Structures
The key mechanism is `#define CREATE_TRACE_POINTS` before including `cdns3-trace.h`. The included header declares events for halt, controller workarounds, doorbells, USB IRQs, endpoint IRQs, control requests, request lifecycle, EP0 queueing, aligned buffers, TRB prepare/complete, ring dumps, endpoint enable/disable, and request-handled decisions.

## Control Flow
There is no runtime control flow in this file beyond C preprocessor tracepoint instantiation. When built, it causes the `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations in `cdns3-trace.h` to produce actual tracepoint definitions instead of only extern declarations.

## Dependencies
It depends on `cdns3-trace.h`, Linux tracepoint infrastructure, and the Makefile-provided include path `-I$(src)` so generated trace code can find the local header.

## Integration Points
`cdns3-gadget.c` and `cdns3-ep0.c` call `trace_cdns3_*` hooks during endpoint configuration, request queueing, TRB programming, interrupts, workarounds, and completions. This object is conditionally linked into `cdns3` when gadget support and tracing are enabled.

## Risks
Tracepoint definitions must appear in exactly one object; duplicating `CREATE_TRACE_POINTS` elsewhere would cause link conflicts, while omitting this object would leave trace calls unresolved when tracing is enabled. The trace header must remain compatible with local debug helpers and data structures.

## Test and Build Signals
Build coverage requires `USB_CDNS3_GADGET` with `CONFIG_TRACING`. Runtime signals include visible `cdns3:*` trace events under ftrace/perf during enumeration and endpoint traffic, with no unresolved trace symbols or duplicate tracepoint definition errors.
