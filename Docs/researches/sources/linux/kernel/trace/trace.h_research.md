# Research: sources/linux/kernel/trace/trace.h

## Purpose
`trace.h` is the central private header for the kernel tracing subsystem. It defines the in-ring-buffer record layouts, trace-array state, tracer callback contract, tracefs helper prototypes, event trigger interfaces, function-graph helpers, snapshot hooks, and many feature-gated glue declarations used by the trace implementation files.

## Important APIs/Data Structures
- `enum trace_type` assigns internal record IDs such as `TRACE_FN`, `TRACE_CTX`, `TRACE_BRANCH`, `TRACE_GRAPH_RET`, `TRACE_OSNOISE`, and `TRACE_FUNC_REPEATS`.
- The `FTRACE_ENTRY*` macro pass over `trace_entries.h` materializes C structs such as `struct ftrace_entry`, `struct ctx_switch_entry`, and `struct trace_branch`.
- `struct trace_array` is the top-level tracing instance: buffers, tracefs dentries, current tracer, flags, PID filters, event files, function tracer ops, snapshot state, cpumasks, and reference counters.
- `struct trace_array_cpu` stores per-CPU latency and task metadata for a trace buffer.
- `struct tracer` is the plugin interface used by tracers for init/reset/start/stop/read/print and option callbacks.
- `struct event_command` describes trigger commands attached to trace events.
- Helper prototypes cover buffer creation, trace iteration, event enablement, PID filters, snapshots, graph tracing, dynamic command parsing, and error logging.

## Control Flow
This header does not execute standalone logic, but it shapes subsystem flow. Trace implementation files include it to share the same record type IDs and `struct trace_array` layout, then register `struct tracer` instances through `register_tracer()`. Trace readers use `struct trace_iterator` and helper prototypes to walk ring buffers and print records. Event triggers are registered as `struct event_command` objects and invoked by trace event paths. Feature blocks provide inline stubs when snapshot, stacktrace, graph tracing, syscall tracing, or event tracing support is disabled.

## Dependencies
The header depends on tracepoint, ftrace, ring buffer, trace events, trace sequence, irq work, workqueue, cpumask, glob, clocksource, and PID-list infrastructure. It also pulls `trace_entries.h` twice with different macro definitions: first to define record structs, later to declare corresponding `struct trace_event_call` objects.

## Integration Points
- Included by most files in `kernel/trace` as the common internal ABI.
- `trace_entries.h` entries must stay synchronized with `enum trace_type` and `trace_assign_type()`.
- Boot-time tracing uses the exported option, tracer, buffer resize, cpumask, and event prototypes.
- Dynamic events and eprobes rely on `MAX_EVENT_NAME_LEN`, `trace_parse_run_command()`, `tracing_log_err()`, event mutex declarations from included trace event headers, and trigger structs.
- Perf function tracing uses the `perf_ftrace_event_register` hook declared here when both perf and function tracing are enabled.

## Risks
- `struct trace_array` is shared across many subsystems; changes can break locking, lifetime, or feature-gated assumptions.
- The macro-generated record layouts are consumed by tracefs format files and user tools, so field changes can become ABI-visible.
- Many declarations have config-dependent stubs; callers must tolerate no-op or error-return behavior when features are disabled.
- The PID, trigger, and snapshot helpers rely on external locking conventions that are not enforced by the type system.

## Test/Build Signals
- A kernel build with broad tracing options validates the macro passes over `trace_entries.h` and the config-gated declarations.
- Tracefs smoke tests should switch tracers, enable events, read `trace` and `trace_pipe`, use snapshots, and exercise PID filters.
- Function graph, perf tracepoint, syscall trace, and dynamic event builds are useful because they consume separate portions of this header.
