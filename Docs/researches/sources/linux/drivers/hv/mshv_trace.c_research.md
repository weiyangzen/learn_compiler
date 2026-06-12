# Research: sources/linux/drivers/hv/mshv_trace.c

## Purpose
This file instantiates the MSHV tracepoints declared in `mshv_trace.h`. It is the single compilation unit that defines tracepoint storage by setting `CREATE_TRACE_POINTS` before including the trace header.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` selects tracepoint definition mode for the Linux tracepoint framework.
- Inclusion of `mshv_trace.h` expands each `TRACE_EVENT()` into the generated tracepoint definitions and helper metadata.

## Control Flow
There is no runtime control flow in this file. At build time, it causes tracepoint definitions to be emitted exactly once. Runtime tracing is controlled by the tracepoint call sites in other files and by the kernel tracing infrastructure.

## Dependencies
It depends entirely on `mshv_trace.h`, which includes Linux tracepoint support and Hyper-V HVDK definitions. The source must remain a standalone tracepoint-definition unit so other files can include `mshv_trace.h` without defining duplicate tracepoints.

## Integration Points
Trace call sites appear in `mshv_root_main.c`, `mshv_root_hv_call.c`, `mshv_irq.c`, `mshv_eventfd.c`, and region/intercept paths through helpers exposed by `mshv_root.h`. This file supplies the backing definitions for those calls.

## Risks
Defining `CREATE_TRACE_POINTS` in more than one source file would create duplicate definitions. Removing this file or failing to compile it would leave trace call sites unresolved. It must include only the trace header, not arbitrary implementation code.

## Test/Build Signals
Build success is the main signal: tracepoint symbols should link once. Runtime signals are visible under the kernel tracing interface as `mshv:*` events when the module is loaded and tracing is enabled.
