# Research: sources/linux/kernel/trace/trace_functions.c

## Purpose

`trace_functions.c` implements the ring-buffer based `"function"` tracer and the dynamic ftrace function-command callbacks for trace control actions. It records function entry IP and caller IP, optionally records arguments or stack traces, optionally compresses repeated calls, and registers commands such as `traceon`, `traceoff`, `stacktrace`, `dump`, and `cpudump` for use with dynamic ftrace filters.

## Important APIs/Data Structures

- Tracer lifecycle: `function_trace_init()`, `function_trace_reset()`, `function_trace_start()`, `func_set_flag()`, and `function_trace`.
- Per-instance ftrace ops: `ftrace_allocate_ftrace_ops()`, `ftrace_free_ftrace_ops()`, `ftrace_create_function_files()`, and `ftrace_destroy_function_files()`.
- Trace callback selection: `select_trace_function()` chooses among plain, args, stack, no-repeat, and stack+no-repeat callbacks based on `func_flags`.
- Main callbacks: `function_trace_call()`, `function_args_trace_call()`, `function_stack_trace_call()`, `function_no_repeats_trace_call()`, and `function_stack_no_repeats_trace_call()`.
- Repeat suppression: per-CPU `trace_func_repeats` allocation and helpers `is_repeat_check()` and `process_repeats()`.
- Dynamic ftrace commands: `ftrace_traceon_cmd`, `ftrace_traceoff_cmd`, `ftrace_stacktrace_cmd`, `ftrace_dump_cmd`, and `ftrace_cpudump_cmd`, all registered from `init_func_cmd_traceon()` when dynamic ftrace is enabled.

## Control Flow

Function tracer initialization requires allocated `tr->ops`, selects the callback for current options, allocates repeat-tracking state if needed, initializes array ops, starts command-line recording, and registers the ftrace function callback. Reset unregisters the callback, stops command-line recording, and resets ops.

Each ftrace callback first checks `tr->function_enabled`, then uses either ftrace recursion locking or per-CPU buffer disable counters depending on whether stack tracing is involved. The callback resolves the true parent IP when function graph tracing redirects returns, generates trace context, and records through `trace_function()`. Stack variants also call `__trace_stack()`. No-repeat variants keep the last function/parent pair per CPU and emit a repeat-summary event before recording a different call.

Changing tracer flags while the function tracer is active computes the new callback and swaps it by unregistering and registering ftrace around the `tr->ops->func` change. Repeat-state allocation is performed before switching to no-repeat modes.

The dynamic ftrace command path registers named commands against set_ftrace_filter-style inputs. Callback parsing supports optional counts and `!` removal. Counted traceon/traceoff use an `ftrace_func_mapper` to hold per-IP counts and memory barriers to avoid double-decrementing when concurrent CPUs change the trace state. Stacktrace and dump commands similarly run per matched function, with dump commands forced to count one.

## Dependencies

This file depends on ftrace core registration, ftrace filters, trace arrays, ring-buffer tracing, stacktrace support, function graph return-address adjustment, command-line recording, dynamic ftrace command registration, and optional function-argument support. It calls `register_ftrace_function()`, `unregister_ftrace_function()`, `ftrace_init_array_ops()`, `ftrace_reset_array_ops()`, `trace_function()`, `__trace_stack()`, `register_ftrace_command()`, `register_ftrace_function_probe()`, and related function-probe mapper helpers.

## Integration Points

- The `"function"` tracer is registered by `init_function_trace()`.
- Non-global trace arrays get their own `ftrace_ops` and filter files; the global array uses global ops.
- Function graph support is integrated by allocating `fgraph_ops` alongside function filter files for instances.
- Tracer options exposed through the tracing options mechanism include `func_stack_trace`, `func-no-repeats`, and `func-args` when configured.
- Dynamic ftrace commands are consumed by filter command syntax rather than per-event trigger files.

## Risks

- Callback swapping while tracing is active must unregister before changing `ops->func`, or ftrace can call a partially updated operation.
- Repeat suppression admits races with interrupts; the file explicitly accepts possible repeat-counter imprecision.
- Stack variants use local IRQ save and per-CPU disabled counters because stack tracing itself can recurse into tracing.
- Counted traceon/traceoff semantics rely on memory barriers around tracing state changes and count updates.
- Parent IP correction depends on function graph tracer internals when returns are routed through `return_to_handler`.
- Instance allocation and cleanup must keep `tr->ops` and `tr->gops` balanced.

## Test/Build Signals

- Build coverage varies with `CONFIG_DYNAMIC_FTRACE`, `CONFIG_STACKTRACE`, `CONFIG_FUNCTION_TRACE_ARGS`, `CONFIG_FUNCTION_GRAPH_TRACER`, and unwinder options.
- Runtime checks should select the `function` tracer, toggle each option, and verify trace output contains function entries, optional args, optional stacks, and repeat summaries.
- Dynamic command tests should add/remove `traceon`, `traceoff`, `stacktrace`, `dump`, and `cpudump` commands through ftrace filter syntax, with counted and unlimited forms.
- Instance tests should verify non-global trace arrays get function filter files and clean them up without leaking ops.
