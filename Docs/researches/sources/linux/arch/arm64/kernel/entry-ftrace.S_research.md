# Research: sources/linux/arch/arm64/kernel/entry-ftrace.S

## Purpose
This file provides the arm64 assembly trampolines for function tracing. It bridges patched callsites into the ftrace core, preserves enough register and frame state for tracing and stack unwinding, and implements the function-graph return hook path.

## Important APIs and Data Structures
- `ftrace_caller`: main tracing trampoline, with two substantially different implementations depending on `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`.
- `ftrace_stub`, `ftrace_stub_graph`: default no-op targets used before specific tracers are installed.
- `_mcount`: stubbed entry for `-pg` instrumented builds; patched callsites may later branch to `ftrace_caller`.
- `ftrace_graph_caller` and `return_to_handler`: function-graph support that rewrites saved return addresses.
- `FREGS_*` offsets describe the on-stack `struct ftrace_regs` layout when saving live register state for callbacks.

## Control Flow
With `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, the compiler emits two patchable NOPs before the normal function prologue. When enabled, those become `mov x9, lr; bl ftrace_caller`. The assembly trampoline saves callsite arguments, LR/PC/SP/FP into a `struct ftrace_regs`, builds two frame records so backtraces remain meaningful, and calls either a specific `ftrace_ops->func` or the generic stub. It then restores live state and either returns to the original callsite continuation or branches to a direct-call trampoline if configured.

Without that mode, the older `_mcount`/`ftrace_caller` path uses frame-pointer walking macros to discover the instrumented function PC, LR, and parent FP. `ftrace_caller` invokes the tracer hook and optionally tail-calls `ftrace_graph_caller`. The graph path calls `prepare_ftrace_return()` with the function PC, pointer to the saved LR slot, and parent FP so the return address can be replaced with `return_to_handler`.

`return_to_handler` runs on the instrumented function's return path. It saves return-value registers and FP into a synthetic `ftrace_regs`, calls `ftrace_return_to_handler()` to recover the original target address, restores return-value registers, and returns there.

## Dependencies
- ftrace ABI definitions and offsets from `asm/ftrace.h` and `asm/asm-offsets.h`.
- Compiler instrumentation modes such as `-fpatchable-function-entry=2` or `-pg`.
- Optional features `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, and `CONFIG_FUNCTION_GRAPH_TRACER`.

## Integration Points
- Callsite patching code elsewhere in ftrace rewrites instructions to land in these trampolines.
- C-side tracer callbacks consume the saved register and frame data prepared here.
- Function-graph tracing depends on the saved-LR rewriting convention implemented by `prepare_ftrace_return()` and `return_to_handler`.

## Risks
- The file encodes calling-convention assumptions very tightly, including which registers are live at patchable entries and how compiler-generated prologues look.
- Reliable unwinding depends on the synthetic frame records matching arm64 frame-pointer conventions.
- Direct-call support must preserve the distinction between the callsite LR and the trampoline entry point; getting that wrong breaks control flow in hard-to-debug ways.
- This code is frequently patched at runtime by ftrace, so instruction layout is part of the ABI with the patching code.

## Test/Build Signals
- Behavior is highly config-dependent and bifurcated between patchable-entry and classic `_mcount` modes.
- Runtime validation comes from enabling function tracing, function-graph tracing, and direct-call tracing without corrupting stack traces or return flow.
- There is no explicit logging here; failures manifest as bad backtraces, crashes during tracing, or missed trace callbacks.
