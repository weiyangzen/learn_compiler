# Research: sources/linux/arch/riscv/include/asm/ptrace.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `ptrace.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `instruction_pointer`, `instruction_pointer_set`, `user_stack_pointer`, `user_stack_pointer_set`, `kernel_stack_pointer`, `frame_pointer`.
- Key types or ABI containers include `struct pt_regs`.
- Notable constants or macros include `_ASM_RISCV_PTRACE_H`, `PTRACE_SYSEMU`, `PTRACE_SYSEMU_SINGLESTEP`, `REG_FMT`, `user_mode`, `MAX_REG_OFFSET`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `instruction_pointer`, `instruction_pointer_set`, `user_stack_pointer`, `user_stack_pointer_set`, `kernel_stack_pointer`, `frame_pointer` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_64BIT` select variants.

## Dependencies
- Explicit includes: `uapi/asm/ptrace.h`, `asm/csr.h`, `linux/compiler.h`.
- Compile-time behavior is gated by `CONFIG_64BIT`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_64BIT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
