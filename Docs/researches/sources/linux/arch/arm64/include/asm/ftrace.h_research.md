# Research: sources/linux/arch/arm64/include/asm/ftrace.h

## Purpose
Defines the arm64 ftrace interface, including call-site sizing, dynamic-ftrace register layout, helper accessors, graph tracing hooks, and compat-syscall matching support.

## Important APIs/Data Structures
- Structs: `dyn_arch_ftrace`, `dyn_ftrace`, `ftrace_ops`, `ftrace_regs`, `__arch_ftrace_regs`.
- Functions and entry points: `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`, `ftrace_regs_get_stack_pointer`, `ftrace_regs_get_argument`, `ftrace_regs_get_return_value`, `ftrace_regs_set_return_value`, `ftrace_override_function_with_return`, `ftrace_regs_get_frame_pointer`, ....
- Important macros/constants: `__ASM_FTRACE_H`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ARCH_SUPPORTS_FTRACE_OPS`, `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `FTRACE_PLT_IDX`, `NR_FTRACE_PLTS`, `ARCH_FTRACE_SHIFT_STACK_TRACER`, `ftrace_get_symaddr`, `HAVE_ARCH_FTRACE_REGS`, ....

## Control Flow
The header models tracing data flow rather than full algorithms. It describes how a traced frame is represented in `__arch_ftrace_regs`, how instruction pointers and arguments are read or modified, and how graph tracing redirects returns through `return_to_handler()`.

## Dependencies
- Direct header dependencies: `<asm/insn.h>`, `<linux/compat.h>`.
- Configuration gates visible in this file: `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_FUNCTION_GRAPH_TRACER`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used by dynamic ftrace, function graph tracing, perf register capture, direct-call trampolines, and syscall tracing filters.

## Risks
Tracing touches live control flow. Wrong register layout or return-address handling can crash instrumented kernels in ways that disappear when tracing is off.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_FUNCTION_GRAPH_TRACER`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
