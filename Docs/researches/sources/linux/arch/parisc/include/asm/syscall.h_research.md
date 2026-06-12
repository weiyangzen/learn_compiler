# Research: sources/linux/arch/parisc/include/asm/syscall.h

## Purpose
Provides PA-RISC syscall register accessors so tracing, seccomp, audit, and generic syscall code can inspect or rewrite in-flight syscalls.

## Important APIs/Data Structures
Key callable interfaces are `syscall_get_nr`, `syscall_set_nr`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_rollback`. Important macros/constants include `_ASM_PARISC_SYSCALL_H_`, `NR_syscalls`.

## Control Flow
The runtime flow is register-centric: helpers read syscall number from `gr[20]`, marshal up to six arguments through `gr[26]` down to `gr[21]`, and treat `gr[28]` as both return-value and error register. The only control split is the compat-aware `syscall_get_arch()` path, which chooses `AUDIT_ARCH_PARISC` or `AUDIT_ARCH_PARISC64` based on task mode.

## Dependencies
Direct dependencies visible in the file include `uapi/linux/audit.h`, `linux/compat.h`, `linux/err.h`, `asm/ptrace.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
The helpers hard-code register assignments for syscall ABI state. Any mismatch with `entry.S` or the actual pt_regs save format would silently break ptrace, seccomp, audit, and restart behavior across all syscalls.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
