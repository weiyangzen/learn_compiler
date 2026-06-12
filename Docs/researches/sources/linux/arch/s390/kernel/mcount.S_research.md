# Research: sources/linux/arch/s390/kernel/mcount.S

## Purpose
Implements the assembly-side ftrace and rethook trampolines for s390, including trace call entry, function-graph return interception, shared hotpatch trampolines, and return-hook callbacks.

## Important APIs/Data Structures
- Tracing entry points: `ftrace_stub`, `ftrace_stub_direct_tramp`, `ftrace_regs_caller`, `ftrace_caller`, and `ftrace_common`.
- Graph tracing: `return_to_handler`.
- Shared hotpatch trampolines: `ftrace_shared_hotpatch_trampoline_br` and optional expoline-based `..._exrl`.
- Return hooks: `arch_rethook_trampoline`.
- Stack-layout macros define where saved GPRs, PSW, and `ftrace_regs`-compatible `pt_regs` live on the temporary tracing stack frames.

## Control Flow
- `ftrace_regs_caller` and `ftrace_caller` build compact tracing frames, save the traced function’s return address and argument registers, then jump into `ftrace_common`.
- `ftrace_common` computes the instrumented callsite IP, loads `ftrace_func` and `function_trace_op`, passes a `ftrace_regs` frame pointer, and branches to the active tracer callback.
- On return, it restores the original or modified return target and resumes the interrupted function.
- `return_to_handler` creates a `ftrace_regs` frame for function-graph tracing and calls `ftrace_return_to_handler`.
- The shared hotpatch trampolines load the interceptor and tail address from trampoline memory, then branch either directly or via expoline sequence.
- `arch_rethook_trampoline` captures a full `pt_regs`-style frame and calls `arch_rethook_trampoline_callback` before resuming via `lpswe`.

## Dependencies
- Depends on layout offsets from `asm-offsets.h`, generic ftrace ABI definitions, nospec branch helpers, and `pt_regs` conventions shared with `entry.S`.
- The C-side tracing backend in `ftrace.c` assumes the exact instruction sequences and frame layout exported here.

## Integration Points
- Compiler-generated mcount/fentry callsites ultimately branch into these entry points.
- `ftrace.c` references the shared trampoline symbol boundaries declared in `ftrace.h`.
- Function-graph tracing and rethook infrastructure rely on the return trampoline symbols defined here.

## Risks
- This file is binary-contract-heavy: saved-register positions, backchain layout, and callback argument registers must match the C tracing code exactly.
- The code must preserve enough state for tracing without violating the instrumented function ABI.
- Spectre mitigation behavior changes the shared hotpatch trampoline body, so mitigation configuration and runtime patching must remain synchronized.

## Test/Build Signals
- Runtime validation comes from basic ftrace, function-graph tracing, and rethook features all producing sane backtraces and return flow.
- Failures tend to be severe: crashes on traced function entry/return or silent corruption of return addresses.
