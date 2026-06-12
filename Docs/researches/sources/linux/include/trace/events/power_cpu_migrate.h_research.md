# Research: sources/linux/include/trace/events/power_cpu_migrate.h

## Purpose
Adds a CPU migration event to the `power` trace system for power-aware scheduler or CPU migration diagnostics.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(cpu_migrate)` records source CPU, destination CPU, and load or task-related migration metadata; the header uses an avoid-double-defining guard for shared power event definitions.

## Control Flow
Call sites emit migration events when work is moved between CPUs. The tracepoint snapshots old/new CPU IDs and associated values before printing a compact migration record.

## Dependencies
Includes `linux/tracepoint.h` and emits into `TRACE_SYSTEM power` rather than a separate namespace.

## Integration Points
Works alongside `power.h` CPU idle/frequency events so tracing tools can correlate CPU migration with power-state transitions.

## Risks
The shared `power` namespace and double-definition guard require careful include ordering. CPU migration is frequent, so enabling the tracepoint can be noisy on busy systems.

## Test/Build Signals
Build validates no duplicate event definitions. Runtime signals are migration records correlated with scheduler activity and CPU power events.
