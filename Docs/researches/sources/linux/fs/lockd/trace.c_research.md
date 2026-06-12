# Research: sources/linux/fs/lockd/trace.c

## Purpose
`trace.c` is the tracepoint definition translation unit for lockd. It sets `CREATE_TRACE_POINTS` before including `trace.h`, causing the trace event declarations in the header to emit storage and definitions exactly once.

## Important APIs/Data Structures
There are no runtime functions or local data structures in this file. Its only meaningful API effect is instantiating the lockd trace events declared by `DEFINE_NLMCLNT_EVENT()` in `trace.h`, such as `nlmclnt_test`, `nlmclnt_lock`, `nlmclnt_unlock`, and `nlmclnt_grant`.

## Control Flow
The compile-time flow is simple: define `CREATE_TRACE_POINTS`, include `"trace.h"`, and let the Linux tracepoint macros expand into definitions. Runtime control flow is supplied by callers of the trace events, not by this file.

## Dependencies
This file depends entirely on `trace.h` and the kernel tracepoint infrastructure. It must be compiled in the same include-path context where `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace` in `trace.h` resolve correctly.

## Integration Points
The file is the required C companion for a trace-event header. Without this translation unit, users could include the trace declarations but the tracepoint symbols would not be defined. It integrates lockd client-side trace events with ftrace/perf/tracefs.

## Risks
The main risk is duplicate or missing tracepoint definitions. Only one source file should define `CREATE_TRACE_POINTS` for this trace system. Moving the file or changing include paths can break `trace/define_trace.h` regeneration semantics.

## Test/Build Signals
Build success indicates the trace header can be instantiated. Runtime signals include tracefs listing the lockd events and enabling events without unresolved symbol failures. Any duplicate definition error during link would point at incorrect tracepoint instantiation.
