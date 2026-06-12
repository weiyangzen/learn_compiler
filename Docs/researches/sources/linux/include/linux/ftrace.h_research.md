# Research: sources/linux/include/linux/ftrace.h

## Purpose
This header is the primary interface for Linux function tracing. It defines callback registration, dynamic call-site patching, register access, direct calls, stack tracing, module handling, and function-graph tracing contracts used by tracing, livepatch-like IP modification, perf, and architecture code.

## Important APIs/Data Structures
Core types include `struct ftrace_ops`, `ftrace_func_t`, `struct dyn_ftrace`, `struct ftrace_hash`, `struct ftrace_graph_ent`, `struct ftrace_graph_ret`, and `struct fgraph_ops`. Important APIs include `register_ftrace_function()`, `unregister_ftrace_function()`, filter setters, direct-call registration, `ftrace_location()`, architecture patching hooks such as `ftrace_make_nop()` and `ftrace_make_call()`, graph registration, stack tracer toggles, and return-address helpers. `FTRACE_OPS_FL_*` and `FTRACE_FL_*` enumerate callback and call-site state.

## Control Flow
At boot or module load, ftrace discovers call sites and stores `dyn_ftrace` records. Registering an `ftrace_ops` applies filters, updates record flags, and asks architecture code to patch nops into calls or calls back into nops. Function entry invokes the registered callback list or optimized trampolines. Function-graph tracing redirects returns through graph handlers.

## Dependencies
The header depends on trace recursion, trace clocks, jump labels, kallsyms, ptrace/register helpers, scheduler state, modules, dynamic ftrace architecture support, and `asm/ftrace.h`.

## Integration Points
Architecture code must implement low-level patching, call-site addresses, register layout, trampolines, and graph return plumbing. Tracing filesystems use regex open/write/release helpers for filters. Modules notify ftrace during init, enable, and release.

## Risks
Code patching is highly sensitive: wrong compare/write behavior can corrupt executable text. `IPMODIFY`, direct calls, and saved registers have exclusivity rules. `ftrace_ops` lifetime is unusual because list links can remain observable after unregister.

## Test/Build Signals
Build matrix should cover `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, direct calls, graph tracing, and disabled stubs. Runtime signals include ftrace selftests, module tracing, filter updates, graph trace entry/return, stack tracer behavior, and architecture patching error paths.
