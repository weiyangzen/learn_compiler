# Research: sources/linux/arch/riscv/include/asm/thread_info.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `thread_info.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `arch_release_task_struct`, `arch_dup_task_struct`.
- Key types or ABI containers include `struct should`, `struct changes`, `struct thread_info`, `struct cfi_state`, `struct task_struct`.
- Notable constants or macros include `_ASM_RISCV_THREAD_INFO_H`, `KASAN_STACK_ORDER`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_ALIGN`, `THREAD_SHIFT`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `arch_release_task_struct`, `arch_dup_task_struct` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_KASAN`, `CONFIG_THREAD_SIZE_ORDER`, `CONFIG_VMAP_STACK`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_64BIT` select variants.

## Dependencies
- Explicit includes: `asm/page.h`, `linux/const.h`, `linux/sizes.h`, `asm/processor.h`, `asm/csr.h`, `asm-generic/thread_info_tif.h`.
- Compile-time behavior is gated by `CONFIG_KASAN`, `CONFIG_THREAD_SIZE_ORDER`, `CONFIG_VMAP_STACK`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_64BIT`, `CONFIG_RISCV_USER_CFI`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_KASAN`, `CONFIG_THREAD_SIZE_ORDER`, `CONFIG_VMAP_STACK`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_64BIT`, `CONFIG_RISCV_USER_CFI` is enabled and the corresponding RISC-V code paths are compiled or exercised.
