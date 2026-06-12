# Research: sources/linux/arch/riscv/include/asm/syscall_wrapper.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `syscall_wrapper.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `__riscv_sys_ni_syscall`.
- Key types or ABI containers include `struct pt_regs`.
- Notable constants or macros include `__ASM_SYSCALL_WRAPPER_H`, `__SYSCALL_SE_DEFINEx`, `SC_RISCV_REGS_TO_ARGS`, `COMPAT_SYSCALL_DEFINEx`, `COMPAT_SYSCALL_DEFINE0`, `COND_SYSCALL_COMPAT`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__riscv_sys_ni_syscall` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_64BIT`, `CONFIG_COMPAT` select variants.

## Dependencies
- Explicit includes: `asm/ptrace.h`.
- Compile-time behavior is gated by `CONFIG_64BIT`, `CONFIG_COMPAT`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_64BIT`, `CONFIG_COMPAT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
