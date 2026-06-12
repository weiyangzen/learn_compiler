# Research: sources/linux/arch/sparc/kernel/ftrace.c

## Purpose
Implements SPARC instruction patching support for dynamic ftrace and function-graph tracing. It rewrites call sites between nop/call forms and redirects the global tracing entry point.

## Important APIs/Data Structures
- `ftrace_call_replace()` builds a SPARC call instruction from an `ip` and destination address.
- `ftrace_modify_code()` uses `cas` plus `flush` and an exception-table fixup to atomically patch instruction words.
- Public hooks include `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_update_ftrace_func()`, and graph-tracer toggles.
- `prepare_ftrace_return()` is the return-hook helper for function-graph tracing.

## Control Flow
- Dynamic ftrace operations compute the old/new instruction encoding and call `ftrace_modify_code()`.
- The patch helper atomically swaps the instruction, flushes the icache line, and reports either success, a fault, or an unexpected replaced value.
- Graph tracing rewrites `ftrace_graph_call` to target either `ftrace_graph_caller` or `ftrace_stub`.
- `prepare_ftrace_return()` decides whether to hook the return address based on pause state and `function_graph_enter()`.

## Dependencies
- Uses core tracing headers, per-task graph tracing state, and architecture support in `<asm/ftrace.h>`.
- Relies on SPARC exception-table semantics for safe text patching.

## Integration Points
- Connects the generic kernel ftrace framework to SPARC text patching rules.
- Function-graph tracing shares return-path behavior with the scheduler/current task state.

## Risks
- Incorrect call displacement encoding or patching the wrong instruction word breaks kernel control flow immediately.
- The code only handles single-word patching patterns; broader text transformations belong elsewhere.

## Test/Build Signals
- Build signals depend on `CONFIG_DYNAMIC_FTRACE` and `CONFIG_FUNCTION_GRAPH_TRACER`.
- Runtime signals are successful trace enable/disable cycles and stable function-graph return hooking without patch faults.
