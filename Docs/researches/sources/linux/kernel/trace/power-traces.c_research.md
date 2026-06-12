# Research: sources/linux/kernel/trace/power-traces.c

## Purpose

`power-traces.c` instantiates and exports power-management tracepoints. By defining `CREATE_TRACE_POINTS` before including `<trace/events/power.h>`, it causes the trace event definitions for power events to allocate their tracepoint objects in this translation unit.

The file then exports selected power tracepoint symbols for GPL modules.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS`: trace-event macro switch that turns event declarations in `<trace/events/power.h>` into definitions.
- `<trace/events/power.h>`: source of the actual power trace event declarations and tracepoint names.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(suspend_resume)`: exports the suspend/resume tracepoint.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(cpu_idle)`: exports the CPU idle-state tracepoint.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(cpu_frequency)`: exports the CPU frequency tracepoint.

The file itself declares no local data structures and no functions.

## Control Flow

There is no runtime control flow in this source file. Its behavior happens at compile and link time through tracepoint macro expansion and symbol export declarations.

When built, the tracepoint definitions are linked into the kernel, and GPL-compatible modules can attach to the exported power tracepoints.

## Dependencies

The file includes basic kernel headers for string/types/workqueue/sched/module context, then includes `<trace/events/power.h>`. The exact event payloads, prototypes, and generated helpers are owned by that trace event header.

It depends on the kernel tracepoint infrastructure and module symbol export support. The selected exported names must match tracepoints defined by the power trace event header.

## Integration Points

Power-management code emits events through the generated power tracepoint helpers. Tracing tools consume the events through ftrace/perf/tracefs infrastructure. GPL modules can register probes against the exported `suspend_resume`, `cpu_idle`, and `cpu_frequency` tracepoints.

This file is the single instantiation point for the power trace events. Other files should include `<trace/events/power.h>` without `CREATE_TRACE_POINTS` when they only need declarations.

## Risks

Defining `CREATE_TRACE_POINTS` in more than one translation unit for the same trace event header would create duplicate definitions. This file must remain the unique owner for power tracepoint instantiation.

Removing or renaming one of the exported tracepoint symbols would break GPL modules that depend on those tracepoints.

Because all event details live in `<trace/events/power.h>`, changes to payload layouts or event names must be coordinated there rather than in this small wrapper.

## Test/Build Signals

Build signals are successful compilation and linking without duplicate tracepoint definitions, plus successful symbol export resolution for the three exported tracepoints.

Runtime signals include visible power events in tracing interfaces when suspend/resume, CPU idle, or CPU frequency transitions occur, and successful GPL module registration against the exported tracepoints.
