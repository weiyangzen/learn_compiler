# Research: sources/linux/samples/ftrace/ftrace-ops.c

## Purpose

Benchmark-style sample for registering normal `ftrace_ops` and measuring overhead under different ops counts and flags.

## Important APIs and Data Structures

Uses module parameters `nr_function_calls`, `nr_ops_relevant`, `nr_ops_irrelevant`, `save_regs`, `assist_recursion`, `assist_rcu`, `check_count`, and `persist`; wraps `struct ftrace_ops` in `struct sample_ops`; calls `register_ftrace_function()`, `unregister_ftrace_function()`, and `ftrace_set_filter_ip()`.

## Control Flow

Init derives ftrace flags from parameters, allocates/registers ops on a relevant tracee and optional irrelevant tracee, times repeated calls to the relevant tracee, optionally checks callback counts, logs nanoseconds per call, and either persists or unregisters and returns `-EINVAL` to unload automatically.

## Dependencies

Depends on dynamic ftrace, optional `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, ktime, compiler noinline/barrier behavior, and module parameter parsing.

## Integration Points

Built by `CONFIG_SAMPLE_FTRACE_OPS`; useful for comparing ftrace dispatch paths and flag overhead on the running architecture.

## Risks

The `ops_check()` loop reads `ops->count` instead of `ops[i].count`, which can under-report per-ops mismatches; returning `-EINVAL` after success is intentional but can look like a load failure; high call counts can stall module insertion.

## Test and Build Signals

Build with sample ftrace ops enabled. Runtime signals are registration logs, timing output, optional count-check warnings only when expected, and visible enabled functions when `persist=1`.
