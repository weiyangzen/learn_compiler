# Research: sources/linux/kernel/trace/rpm-traces.c

## Purpose
`rpm-traces.c` instantiates and exports runtime power-management tracepoints. It is a compact tracepoint definition unit: defining `CREATE_TRACE_POINTS` before including the RPM trace event header causes storage and probe registration data for the RPM events to be emitted here.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` selects tracepoint definition mode for `<trace/events/rpm.h>`.
- Exported GPL tracepoints: `rpm_return_int`, `rpm_idle`, `rpm_suspend`, and `rpm_resume`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL()` makes these tracepoints available to GPL modules.

## Control Flow
There is no active runtime control flow in this file beyond static tracepoint definition. At build time, including `<trace/events/rpm.h>` with `CREATE_TRACE_POINTS` expands the event declarations into concrete tracepoint objects. The four export statements then publish selected RPM tracepoint symbols.

## Dependencies
- RPM trace event declarations from `<trace/events/rpm.h>`.
- Tracepoint infrastructure and module symbol export support.
- Header dependencies for runtime PM tracepoint payload types, including scheduler, workqueue, USB, string, and base type headers.

## Integration Points
- Runtime PM code can call the generated tracepoint functions declared by the RPM event header.
- External GPL modules can attach to the exported tracepoint symbols.
- Tracing tools and tracefs can enable and decode the RPM idle, suspend, resume, and return-value events.

## Risks
- This file must remain the single definition unit for these RPM tracepoints; defining `CREATE_TRACE_POINTS` for the same header elsewhere would create duplicate definitions.
- Removing an export can break GPL modules that attach to the RPM tracepoints.
- Event ABI changes are controlled by the included trace event header, but this file is the linkage point that makes them real.

## Test/Build Signals
- Successful linking proves the RPM tracepoints have exactly one definition.
- `/sys/kernel/tracing/events/rpm/` should contain the generated events when tracing is enabled.
- GPL modules referencing exported RPM tracepoints should resolve their symbols.
