# Research: sources/linux/arch/arm/include/asm/ftrace.h

## Purpose
Defines the ARM-facing interface used by the ftrace subsystem in low-level execution paths.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__gnu_mcount_nc`, `ftrace_call_adjust`, `return_address`.
- Important data structures include structs `dyn_arch_ftrace`.
- Notable macros or constants include `_ASM_ARM_FTRACE`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ARCH_SUPPORTS_FTRACE_OPS`, `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `ftrace_return_address`, `ARCH_HAS_SYSCALL_MATCH_SYM_NAME`.
- Extern symbols referenced or declared here include `__gnu_mcount_nc`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_ARM_MODULE_PLTS`, `CONFIG_FRAME_POINTER`, `CONFIG_ARM_UNWIND`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `__gnu_mcount_nc`, `ftrace_call_adjust`, `return_address` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `dyn_arch_ftrace`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_ARM_MODULE_PLTS`, `CONFIG_FRAME_POINTER`, `CONFIG_ARM_UNWIND`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `__gnu_mcount_nc`, `ftrace_call_adjust`, `return_address`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `_ASM_ARM_FTRACE` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 6 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
