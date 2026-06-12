# Research: sources/linux/kernel/trace/trace_irqsoff.c

## Purpose

This file implements the latency tracers that measure sections where hard IRQs and/or preemption are disabled. Depending on configuration it registers the `irqsoff`, `preemptoff`, and `preemptirqsoff` tracers, records the longest observed critical section in the tracing max buffer, and optionally traces function or function-graph activity during the critical section.

## Important APIs and Data Structures

- `irqsoff_trace`, `tracer_enabled`, `trace_type`, and per-CPU `tracing_cpu` hold the active trace array, global enable state, selected measurement mode, and per-CPU active-measurement guard.
- `TRACER_IRQS_OFF` and `TRACER_PREEMPT_OFF` select whether IRQ-disabled state, preempt-disabled state, or both start/stop timing windows.
- `max_trace_lock` and `max_sequence` serialize updates of the maximum latency snapshot and reject stale measurements that overlapped another max update.
- `start_critical_timing()` and `stop_critical_timing()` are the central measurement entry/exit helpers.
- `check_critical_timing()` computes elapsed time, filters by `tracing_thresh` or `tr->max_latency`, records stack/function entries, and updates the max trace via `update_max_tr_single()`.
- Function tracing integration uses `irqsoff_tracer_call()`, `register_irqsoff_function()`, `unregister_irqsoff_function()`, and `irqsoff_function_set()`.
- Function graph integration, when enabled, uses `fgraph_ops`, `irqsoff_graph_entry()`, `irqsoff_graph_return()`, `irqsoff_display_graph()`, and graph-aware open/close/print header callbacks.
- Exported helpers `start_critical_timings()` and `stop_critical_timings()` allow other kernel paths to bracket idle or special critical timing windows.
- Tracer descriptors `irqsoff_tracer`, `preemptoff_tracer`, and `preemptirqsoff_tracer` provide callbacks for trace core registration.

## Control Flow

Initialization runs from `core_initcall(init_irqsoff_tracer)`, conditionally registering the configured tracers. Selecting a tracer calls its `.init`, sets `trace_type`, saves current trace flags, forces overwrite/latency/pause-on-trace behavior, initializes ftrace array ops, and starts function or graph tracing when requested. IRQ/preempt transition hooks (`tracer_hardirqs_off/on`, `tracer_preempt_off/on`) call `start_critical_timing()` when entering a monitored disabled state and `stop_critical_timing()` when leaving it. Start records the timestamp, call site, and sequence; stop clears the active CPU guard, emits a final function entry, and asks `check_critical_timing()` to update the max snapshot if the latency is reportable. Reset unregisters ftrace callbacks, restores saved flags, and clears the busy flag.

## Dependencies

The implementation depends on trace core facilities from `trace.h`, ftrace and function graph APIs, latency tracer max-buffer helpers, kallsyms, kprobes annotations, and `trace/events/preemptirq.h`. It is heavily gated by `CONFIG_IRQSOFF_TRACER`, `CONFIG_PREEMPT_TRACER`, `CONFIG_FUNCTION_TRACER`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_FTRACE_SELFTEST`.

## Integration Points

The public integration is through the trace core `struct tracer` registry and through hardirq/preempt transition callbacks defined alongside `trace_preemptirq.c`. It also participates in ftrace flag handling via `.flag_changed`, uses max latency reporting through `.use_max_tr` and `.print_max`, and exposes graph formatting when `TRACE_ITER(DISPLAY_GRAPH)` is enabled on the top-level trace array. Self-test hooks are wired through the tracer descriptors when selftests are built.

## Risks

- The tracer is intentionally global for latency tracking; `irqsoff_busy` prevents concurrent activation, but misuse around trace instance selection can produce `-EBUSY`.
- Measurement accuracy depends on careful recursion guards (`data->disabled`, `tracing_cpu`) and sequence checks; changes here risk tracing recursion or false max-latency snapshots.
- Function graph toggling stops and restarts the tracer and resets per-CPU state, so flag changes can discard current max data.
- The scoped source contains a duplicated declaration of `struct trace_array_cpu *data;` in `irqsoff_graph_return()`, which is a direct compile-time risk in this local tree.

## Test and Build Signals

Build coverage depends on combinations of IRQSOFF, PREEMPT, function tracer, graph tracer, and selftest configs. Runtime signals include selecting `current_tracer` as `irqsoff`, `preemptoff`, or `preemptirqsoff`, observing `tr->max_latency`, latency-format trace output, graph output under `display-graph`, and selftest callbacks such as `trace_selftest_startup_irqsoff`.
