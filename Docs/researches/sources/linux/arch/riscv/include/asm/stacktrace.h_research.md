# Research: sources/linux/arch/riscv/include/asm/stacktrace.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `stacktrace.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `walk_stackframe`, `dump_backtrace`, `on_thread_stack`, `DECLARE_PER_CPU`.
- Key types or ABI containers include `struct stackframe`, `struct task_struct`, `struct pt_regs`.
- Notable constants or macros include `_ASM_RISCV_STACKTRACE_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `walk_stackframe`, `dump_backtrace`, `on_thread_stack`, `DECLARE_PER_CPU` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_VMAP_STACK` select variants.

## Dependencies
- Explicit includes: `linux/sched.h`, `asm/ptrace.h`.
- Compile-time behavior is gated by `CONFIG_VMAP_STACK`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_VMAP_STACK` is enabled and the corresponding RISC-V code paths are compiled or exercised.
