# Research: sources/linux/include/trace/misc/sunrpc.h

## Purpose
Provides reusable trace formatting helpers for SUNRPC PID, client-id, and task identifier printf specifier constants. These headers are not tracepoint providers themselves; they centralize symbolic decoding snippets used by trace event `TP_printk` clauses elsewhere.

## Important APIs/Data Structures
The public surface is a set of preprocessor helpers including `_TRACE_SUNRPC_BASE_H`, `SUNRPC_TRACE_PID_SPECIFIER`, `SUNRPC_TRACE_CLID_SPECIFIER`, `SUNRPC_TRACE_TASK_SPECIFIER`. Referenced structures or types detected in the file include none. These macros typically expand to `__print_symbolic`, `__print_flags`, or printf-specifier fragments rather than exported C functions.

Substantive local helper macros/constants:
- `SUNRPC_TRACE_PID_SPECIFIER` = `"%08x"`
- `SUNRPC_TRACE_CLID_SPECIFIER` = `"%08x"`
- `SUNRPC_TRACE_TASK_SPECIFIER` = `\`

## Control Flow
There is no runtime branch structure in this file. The macros are expanded inside trace-event print expressions, and the actual decoding happens when the tracing subsystem renders a recorded event. Any list macro, such as an RDMA event list, is compile-time input for symbolic-print table construction.

## Dependencies
Direct includes are `<linux/tracepoint.h>`. The helpers depend on constants from the relevant subsystem headers and on trace output helpers supplied by the generic trace-event stage macros.

## Integration Points
Trace event headers include these helpers to avoid duplicating symbolic tables. The integration contract is the exact symbolic mapping between numeric subsystem constants and strings shown in tracefs, perf, or other trace readers.

## Risks
If a subsystem adds or renumbers constants without updating these helpers, traces remain buildable but become incomplete or misleading. Because the helpers expand inside `TP_printk`, syntax errors or mismatched format fragments can break every trace event that includes the helper.

## Test/Build Signals
Build coverage comes from compiling trace events that include this helper. Runtime signals are trace output lines that show readable symbolic names instead of raw or unknown numeric values for the associated subsystem constants.
