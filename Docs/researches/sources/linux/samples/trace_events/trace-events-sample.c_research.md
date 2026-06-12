# Research: sources/linux/samples/trace_events/trace-events-sample.c

## Purpose
Generate activity for sample tracepoints defined in `trace-events-sample.h`.

## Important APIs/Data Structures
Uses `CREATE_TRACE_POINTS`, `kthread_run`, `kthread_stop`, `trace_foo_bar`, template trace functions, conditional tracepoints, and registration callbacks `foo_bar_reg`/`foo_bar_unreg`.

## Control Flow
Module init starts `event-sample`, which sleeps and emits several tracepoints once per second. Enabling tracepoints with callback functions starts a second thread `event-sample-fn`; unregistering stops it when the count reaches zero. Module exit stops all running threads under a mutex.

## Dependencies
Requires kernel tracing and kthread support.

## Integration Points
Integrates generated tracepoint calls with tracing registration callbacks and module lifecycle.

## Risks
Threads run until module exit or tracepoint disable; callback count handling relies on balanced registration/unregistration.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_TRACE_EVENTS`; runtime signals include trace events under `/sys/kernel/tracing/events/sample-trace`.
