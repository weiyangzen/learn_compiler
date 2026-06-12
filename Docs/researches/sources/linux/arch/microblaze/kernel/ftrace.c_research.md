# Research: sources/linux/arch/microblaze/kernel/ftrace.c

## Purpose
Implements MicroBlaze-specific dynamic ftrace and function-graph tracing code patching.

## Important APIs/Data Structures
Key entry points are `prepare_ftrace_return()`, `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_update_ftrace_func()`, `ftrace_enable_ftrace_graph_caller()`, and `ftrace_disable_ftrace_graph_caller()`. It uses per-site instruction rewriting via `ftrace_modify_code()`.

## Control Flow
For graph tracing, `prepare_ftrace_return()` attempts to replace the saved parent return address with `return_to_handler`, using exception-table protected loads/stores, then flushes caches and either stops graph tracing on fault or records the edge with `function_graph_enter()`. For dynamic ftrace, `ftrace_modify_code()` stores a new instruction word and flushes caches. `ftrace_make_nop()` records the original call-site instruction sequence once, then rewrites the site to a branch-over or NOP sequence. `ftrace_make_call()` restores the recorded call encoding. `ftrace_update_ftrace_func()` patches the target used by the assembly trampoline.

## Dependencies
Depends on `linux/ftrace.h`, cache flush helpers, and the assembly trampolines in `mcount.S`.

## Integration Points
Works with `_mcount`, `ftrace_call`, `ftrace_call_graph`, and `return_to_handler` in `mcount.S`, plus generic ftrace and function-graph infrastructure.

## Risks
Self-modifying code is protected only by fault handling and cache maintenance; wrong instruction encodings or missed cache flushes would crash tracing or normal execution. The file also relies on a single recorded call-site pattern.

## Test/Build Signals
Runtime signals include `pr_debug()` traces and WARN/stop behavior on faulted graph-return patching. Build gating is via `CONFIG_DYNAMIC_FTRACE` and `CONFIG_FUNCTION_GRAPH_TRACER`.
