# Research: sources/linux/arch/sh/include/asm/ftrace.h

## Purpose
Defines SH function tracing hooks, frame interpretation rules, and mcount/ftrace patching support contracts.

## Important APIs/Data Structures
- Primary callable routines include `mcount`, `prepare_ftrace_return`, `return_address`, `arch_ftrace_nmi_enter`, `arch_ftrace_nmi_exit`.
- Key data structures or typed layouts include `struct dyn_arch_ftrace`.
- Important macros and constants include `__ASM_SH_FTRACE_H`, `MCOUNT_INSN_SIZE`, `FTRACE_SYSCALL_MAX`, `MCOUNT_ADDR`, `CALL_ADDR`, `STUB_ADDR`, `GRAPH_ADDR`, `CALLER_ADDR`, ....

## Control Flow
- The file's executable flow is concentrated in `mcount`, `prepare_ftrace_return`, `return_address`, `arch_ftrace_nmi_enter`, `arch_ftrace_nmi_exit`, which are the main entry points other SH code reaches.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_TRACER`.
- Cross-file linkage is visible through extern declarations like `mcount`, `return_address`, `arch_ftrace_nmi_enter`, `arch_ftrace_nmi_exit`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `mcount`, `prepare_ftrace_return`, `return_address`, `arch_ftrace_nmi_enter`, `arch_ftrace_nmi_exit`.
- File shape signal: this header is 58 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
