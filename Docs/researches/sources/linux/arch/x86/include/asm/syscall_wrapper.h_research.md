# Research: sources/linux/arch/x86/include/asm/syscall_wrapper.h

## Purpose
Provides a declaration-heavy architecture header for system-call ABI glue. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `__x64_sys_ni_syscall`, `__ia32_sys_ni_syscall`, `__x64_sys_getcpu`, `__x64_sys_gettimeofday`, `__x64_sys_time`, `name`, `sname`
- Notable macros/constants: `_ASM_X86_SYSCALL_WRAPPER_H`, `SC_X86_64_REGS_TO_ARGS`, `SYSCALL_PT_ARG6`, `SYSCALL_PT_ARG5`, `SYSCALL_PT_ARG4`, `SYSCALL_PT_ARG3`, `SYSCALL_PT_ARG2`, `SYSCALL_PT_ARG1`, `SYSCALL_PT_ARGS`, `__SC_COMPAT_CAST`, `SC_IA32_REGS_TO_ARGS`, `__SYS_STUB0`, ...

## Control Flow
The header exposes entry points such as `__x64_sys_ni_syscall`, `__ia32_sys_ni_syscall`, `__x64_sys_getcpu`, `__x64_sys_gettimeofday`, `__x64_sys_time` that other x86 code calls as part of its runtime path. Inline helpers like `name`, `sname` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SYSCALL_WRAPPER_H`, `SC_X86_64_REGS_TO_ARGS`, `SYSCALL_PT_ARG6`, `SYSCALL_PT_ARG5` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/ptrace.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `__x64_sys_ni_syscall`, `__ia32_sys_ni_syscall`, `__x64_sys_getcpu`, `__x64_sys_gettimeofday`.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere syscall_wrapper.h is included.
- Link/build signal: providers and callers of `__x64_sys_ni_syscall`, `__ia32_sys_ni_syscall`, `__x64_sys_getcpu`, `__x64_sys_gettimeofday` must still agree on prototypes and calling convention.
