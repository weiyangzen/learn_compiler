# Research: sources/linux/arch/riscv/include/asm/syscall.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `syscall.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`.
- Key types or ABI containers include `struct task_struct`, `struct pt_regs`, `struct riscv_hwprobe`.
- Notable constants or macros include `_ASM_RISCV_SYSCALL_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_64BIT`, `CONFIG_COMPAT` select variants.

## Dependencies
- Explicit includes: `asm/hwprobe.h`, `uapi/linux/audit.h`, `linux/sched.h`, `linux/err.h`.
- Compile-time behavior is gated by `CONFIG_64BIT`, `CONFIG_COMPAT`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_64BIT`, `CONFIG_COMPAT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
