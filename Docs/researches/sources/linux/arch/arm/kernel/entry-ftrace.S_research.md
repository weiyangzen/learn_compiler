# Research: sources/linux/arch/arm/kernel/entry-ftrace.S

## Purpose
Provides the assembly trampolines behind ARM `mcount`, dynamic ftrace, regs-based tracing, and function-graph tracing.

## Important APIs/Data Structures
Exports `__gnu_mcount_nc`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_graph_caller`, `ftrace_graph_regs_caller`, `return_to_handler`, and stubs such as `ftrace_stub`. Uses macros `mcount_enter`, `mcount_exit`, `mcount_get_lr`, and frame layouts compatible with `pt_regs`.

## Control Flow
The file captures the instrumented function and caller addresses, decides whether tracing is active or stubbed out, and branches into the current `ftrace` callback. Regs variants synthesize a register frame on the stack before calling tracing code. Graph-tracer variants invoke `prepare_ftrace_return()` so the function return address can be redirected to `return_to_handler`.

## Dependencies
Depends on `asm/ftrace.h`, unwind annotations, and the C-side patching/tracing functions updated by `ftrace.c`.

## Integration Points
Works with compiler-emitted `-pg` calls, dynamic text patching, graph tracing, and optional function tracing with register snapshots.

## Risks
This code must be transparent to both caller and callee. Any stack-layout drift or register clobber breaks tracing or arbitrary kernel functions. It is also tightly coupled to the code sequences patched by `ftrace.c`.

## Test/Build Signals
Working function tracing, graph tracing, and clean returns from traced functions are the runtime signals. Assembly and unwind correctness are required for build success.
