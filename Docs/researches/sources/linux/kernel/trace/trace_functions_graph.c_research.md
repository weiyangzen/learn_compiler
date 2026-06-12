# Research: sources/linux/kernel/trace/trace_functions_graph.c

## Purpose

`trace_functions_graph.c` implements the `"function_graph"` tracer. It records function entry and return events, computes durations, optionally skips interrupt functions or sleep time, prints nested graph output, supports return values/return addresses/arguments when configured, and exposes `max_graph_depth`.

## Important APIs/Data Structures

- Tracer lifecycle: `graph_trace_init()`, `graph_trace_reset()`, `graph_trace_update_thresh()`, `func_graph_set_flag()`, and `graph_trace`.
- Fgraph operation management: global `funcgraph_ops`, per-instance `allocate_fgraph_ops()`, `free_fgraph_ops()`, and `init_array_fgraph_ops()`.
- Event records: `TRACE_GRAPH_ENT`, optional `TRACE_GRAPH_RETADDR_ENT`, and `TRACE_GRAPH_RET`, registered as trace events during `init_graph_trace()`.
- Runtime callbacks: `trace_graph_entry()`, `trace_graph_entry_args()`, `trace_graph_return()`, and `trace_graph_thresh_return()`.
- Timing state: per-ret-stack `struct fgraph_times` stores calltime and optionally sleeptime; `fgraph_no_sleep_time` tracks no-sleep-time users.
- Output state: `struct fgraph_data` with per-CPU `fgraph_cpu_data` tracks last PID, nesting depth, IRQ-depth filtering, failed partial output, and entry functions.
- Trace options: CPU, overhead, duration, IRQs, proc, abstime, tail, retval, retval-hex, retaddr, args, and sleep-time flags.

## Control Flow

Initialization registers graph trace event types and then registers the tracer. A separate fs initcall creates `max_graph_depth`. When the tracer starts, `graph_trace_init()` selects entry and return callbacks based on current options and tracing threshold, adjusts global skip counters for IRQ and sleep-time options, publishes callback changes with a memory barrier, registers fgraph ops, and starts command-line recording.

On function entry, `graph_entry()` checks notrace state, graph filters, IRQ skipping, and reserves fgraph private data for call time and optional sleep time. If `tracing_thresh` is set, entry records are suppressed and only qualifying return records are emitted. Otherwise the function entry record is written, optionally with return address and captured arguments.

On return, `trace_graph_return()` retrieves the saved call time, adjusts it when sleep time should be excluded, and writes a return event. `trace_graph_thresh_return()` does the same but suppresses returns below `tracing_thresh`.

Output formatting is handled by `print_graph_function_flags()`, which dispatches entry, retaddr-entry, return, and comment records. Entry printing peeks ahead to collapse leaf functions into a single line when the next event is the matching return. Nested entries print opening braces; return events print closing braces with optional duration, return value, return address, function tail comments, and overrun data. Header generation adapts to selected context columns and latency format.

Flag changes while active update counters or unregister/re-register graph ops when switching argument capture.

## Dependencies

This file depends on function graph ftrace APIs, trace arrays, ring buffers, trace output helpers, command-line lookup, trace clocks, fgraph per-task private data, optional return-value and return-address support, optional function argument access, and tracefs file creation. It uses `register_ftrace_graph()`, `unregister_ftrace_graph()`, `fgraph_reserve_data()`, `fgraph_retrieve_data()`, `ftrace_graph_notrace_addr()`, `ftrace_graph_ignore_func()`, `ftrace_graph_addr_finish()`, and `register_trace_event()`.

## Integration Points

- The `"function_graph"` tracer is user-selectable through the tracing current tracer interface.
- `TRACE_GRAPH_*` records integrate with the generic trace event printer and with graph-specific `print_line`.
- Function profiler sleep-time behavior shares the global `fgraph_no_sleep_time` counter.
- `max_graph_depth` is exposed through tracefs and writes to global `fgraph_max_depth`.
- Function tracer instance setup calls `allocate_fgraph_ops()` so graph filtering can be available for trace instances.

## Risks

- Entry/return pairing is vulnerable to ring-buffer loss; output tracks `enter_funcs` and prints function tails when mismatches occur.
- Leaf detection consumes or peeks ring-buffer events and has partial-line recovery state; buffer overflow handling must preserve iterator correctness.
- Global counters `ftrace_graph_skip_irqs` and `fgraph_no_sleep_time` must remain balanced across init/reset and option toggles.
- Callback changes require unregister/re-register and memory barriers so fgraph does not use stale function pointers.
- No-sleep-time math depends on task `ftrace_sleeptime` snapshots and ret-stack private data sizes.
- Atomic-context output paths such as `ftrace_dump()` require GFP_ATOMIC allocation in `graph_trace_open()`.

## Test/Build Signals

- Build coverage varies with `CONFIG_FUNCTION_GRAPH_RETVAL`, `CONFIG_FUNCTION_GRAPH_RETADDR`, `CONFIG_FUNCTION_TRACE_ARGS`, `CONFIG_FUNCTION_PROFILER`, and ftrace selftests.
- Runtime checks should select `function_graph`, verify nested output, leaf compaction, headers, duration/overhead markers, IRQ filtering, sleep-time toggling, and threshold behavior.
- Option tests should toggle `funcgraph-args`, `funcgraph-retaddr`, `funcgraph-retval`, `funcgraph-tail`, and context columns while active.
- Tracefs tests should read/write `max_graph_depth` and confirm depth limiting behavior through graph tracing.
