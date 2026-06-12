# Research: sources/linux/kernel/trace/trace_branch.c

## Purpose
`trace_branch.c` implements branch profiling support for annotated `likely()`/`unlikely()` sites and, when configured, an active branch tracer that logs branch prediction hit/miss records into the ftrace ring buffer.

## Important APIs/Data Structures
- `ftrace_likely_update()` is exported and updates per-site `struct ftrace_likely_data` counters.
- Under `CONFIG_BRANCH_TRACER`, `branch_trace` registers a tracer named `branch`.
- `probe_likely_condition()` records `struct trace_branch` events of type `TRACE_BRANCH`.
- `enable_branch_tracing()` and `disable_branch_tracing()` manage global branch tracer enablement.
- `annotated_branch_stats` and `all_branch_stats` expose sorted branch profiling views through `trace_stat`.

## Control Flow
Compiler-instrumented branch sites call `ftrace_likely_update()`. Constants are counted as always-correct, then the active branch tracer hook is called if enabled, and correct/incorrect counters are updated. When the `branch` tracer is selected, `branch_trace_init()` records the trace array pointer and increments `branch_tracing_enabled`. On each branch, `probe_likely_condition()` avoids recursion, checks tracing state for the CPU, reserves a ring-buffer event, copies the function and basename of the file, stores line and correctness, and commits. Stat tracers iterate linker sections containing branch profile data and print miss percentages.

## Dependencies
The file depends on ftrace branch profiling data sections, ring buffer helpers, trace event registration, trace stat registration, kallsyms/seq output support, and config options `CONFIG_BRANCH_TRACER` and `CONFIG_PROFILE_ALL_BRANCHES`.

## Integration Points
- Uses the `TRACE_BRANCH` record layout from `trace_entries.h`.
- Registers a trace event printer and tracer during `core_initcall`.
- Registers branch stat views during `fs_initcall`.
- Exported `ftrace_likely_update()` is called from instrumented likely/unlikely macros outside this file.

## Risks
- Counter updates in `ftrace_likely_update()` are marked FIXME for atomicity, so concurrent updates can lose counts.
- The tracer copies function/file strings instead of storing module pointers to avoid use-after-free after module unload.
- Recursion protection relies on `current->trace_recursion & TRACE_BRANCH_BIT`.
- Branch tracing can be high volume and perturb branch behavior.

## Test/Build Signals
- Build with `CONFIG_TRACE_BRANCH_PROFILING`, `CONFIG_BRANCH_TRACER`, and optionally `CONFIG_PROFILE_ALL_BRANCHES`.
- Runtime checks include selecting `current_tracer=branch`, reading `trace` for `[ ok ]` and `[ MISS ]` entries, and inspecting `trace_stat/branch_annotated`.
- Selftest coverage is available through `trace_selftest_startup_branch` when ftrace selftests are enabled.
