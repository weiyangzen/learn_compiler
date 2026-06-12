# Research: sources/linux/arch/arm64/include/asm/syscall_wrapper.h

## Purpose
This header defines the arm64-specific macro expansion used by `SYSCALL_DEFINE*` and compat syscall declarations so the generic syscall framework can decode arguments from `pt_regs`.

## Important APIs/data structures
Important macros are `SC_ARM64_REGS_TO_ARGS`, `__SYSCALL_DEFINEx`, `SYSCALL_DEFINE0`, `COND_SYSCALL`, and under `CONFIG_COMPAT`, `COMPAT_SYSCALL_DEFINEx`, `COMPAT_SYSCALL_DEFINE0`, and `COND_SYSCALL_COMPAT`. It also declares `__arm64_sys_ni_syscall()`.

## Control flow
The generated wrapper path is consistent: an `asmlinkage` entry point receives `const struct pt_regs *regs`, expands register values into typed arguments, passes them through the sign/size-extension helper layer, invokes the underlying `__do_sys*` function, runs generic type tests/protection macros, and returns the result. Compat wrappers follow the same shape but use the compat-specific delousing path.

## Dependencies
It depends on the `pt_regs` layout from `asm/ptrace.h` and on the generic syscall macro machinery that provides `__MAP`, `__SC_*`, `ALLOW_ERROR_INJECTION`, and metadata macros.

## Integration points
Every arm64 syscall defined with the generic syscall macros eventually expands through this header, so it is central to native and compat syscall ABI glue.

## Risks
Macro-heavy wrappers are easy to break through subtle argument-order or casting mistakes. Because these wrappers define the callable symbol names (`__arm64_sys_*` and `__arm64_compat_sys_*`), changing them would break syscall table linkage.

## Test/build signals
Build coverage is broad because all syscall definitions compile through these macros. Runtime validation comes from successful native and compat syscalls, error injection hooks, and syscall metadata/tracing.
