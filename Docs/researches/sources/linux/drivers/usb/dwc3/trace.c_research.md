# Research: sources/linux/drivers/usb/dwc3/trace.c

## Purpose
This file instantiates the DWC3 tracepoints declared in `trace.h`. It is intentionally small: defining `CREATE_TRACE_POINTS` before including the trace header causes the Linux tracepoint machinery to emit the concrete tracepoint definitions in exactly one compilation unit.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` selects tracepoint definition mode.
- Including `trace.h` expands the DWC3 trace event declarations for register I/O, events, control requests, gadget requests, endpoint commands, TRBs, endpoints, and PRTCAP changes.

## Control Flow
There is no runtime control flow in this file beyond module/object initialization of tracepoint metadata performed by the kernel trace infrastructure.

## Dependencies
It depends entirely on `trace.h` and Linux tracepoint generation rules. Only one source file should define `CREATE_TRACE_POINTS` for this trace system.

## Integration Points
- Provides tracepoint symbols consumed by `io.h`, `gadget.c`, and other DWC3 files that call `trace_dwc3_*()`.
- Integrates with ftrace/perf trace event infrastructure under the `dwc3` trace system.

## Risks
- Removing or duplicating this file's `CREATE_TRACE_POINTS` usage would cause missing symbols or duplicate tracepoint definitions.
- Any trace event signature change in `trace.h` must remain synchronized with call sites.

## Test/Build Signals
- Build should produce concrete `trace_dwc3_*` symbols without duplicate-definition errors.
- Runtime signal is availability of DWC3 events in tracefs and successful tracing of register, command, TRB, request, and endpoint activity.
