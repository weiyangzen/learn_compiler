# Research: sources/linux/arch/x86/kernel/ftrace_32.S

## Purpose
Provides the 32-bit assembly entry stubs for function tracing and function graph tracing. The file translates raw `mcount`/`fentry` call frames into the calling convention expected by the C ftrace callbacks and exposes labels that `ftrace.c` patches at runtime.

## Important APIs/Data Structures
- `ftrace_caller` saves caller state, derives the traced instruction pointer and parent return address, loads `function_trace_op`, and calls through the patchable `ftrace_call` site.
- `ftrace_regs_caller` fabricates a `pt_regs`-like frame so register-consuming tracers can run in an emulated breakpoint-style environment.
- `ftrace_graph_caller` invokes `prepare_ftrace_return()` to replace the saved return address for graph tracing.
- `return_to_handler` restores minimal state and jumps to the address returned by `ftrace_return_to_handler()`.
- Symbols `__fentry__`, `ftrace_stub`, and `ftrace_stub_direct_tramp` are the patch targets or inert fallbacks referenced from C.

## Control Flow
Normal tracing arrives through `ftrace_caller`, which optionally reconstructs a frame-pointer chain, saves volatile registers, computes `ip - MCOUNT_INSN_SIZE`, derives the parent IP, and calls the current tracer. Register-enabled tracing instead allocates a synthetic exception frame, populates it from the live stack and registers, calls the tracer with a `pt_regs` pointer, then copies any modified IP/EAX back into the real return path. Graph tracing uses a lighter stub that asks C code whether to replace the saved return address, while `return_to_handler` runs on function exit to hand control to the graph tracer before tail-jumping back to the original return site.

## Dependencies
Depends on tracing globals like `function_trace_op`, C helpers such as `prepare_ftrace_return()` and `ftrace_return_to_handler()`, and frame/pt_regs offsets from x86 asm headers. Its exact label layout is consumed by `ftrace.c` when patching call targets.

## Integration Points
This file is the hot-path runtime half of x86 dynamic tracing on 32-bit kernels. `ftrace.c` patches its internal call sites, while compiler-inserted `__fentry__`/`mcount` call sites are redirected here when tracing is enabled.

## Risks
Stack layout mistakes here would silently corrupt returns or tracer arguments. The synthetic `pt_regs` path is especially fragile because it hand-builds a partial exception frame and must keep offsets consistent with C-side expectations.

## Test/Build Signals
Build signals are successful assembly with exported `__fentry__` and the expected global labels. Runtime signals are working basic/function-graph tracing on 32-bit x86 without broken stack traces or return-path corruption.
