# Research: sources/linux/arch/riscv/include/asm/usercfi.h

## Purpose
Declares user-mode control-flow-integrity and shadow-stack state for RISC-V tasks, along with the prctl-facing management helpers.

## Important APIs/Data Structures
- Callable helpers and entry points include `shstk_alloc_thread_stack`, `shstk_release`, `set_shstk_base`, `get_shstk_base`, `set_active_shstk`, `is_shstk_enabled`.
- Key types or ABI containers include `struct task_struct`, `struct kernel_clone_args`, `struct cfi_state`.
- Notable constants or macros include `_ASM_RISCV_USERCFI_H`, `CMDLINE_DISABLE_RISCV_USERCFI_FCFI`, `CMDLINE_DISABLE_RISCV_USERCFI_BCFI`, `CMDLINE_DISABLE_RISCV_USERCFI`, `PR_SHADOW_STACK_SUPPORTED_STATUS_MASK`, `shstk_alloc_thread_stack`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `shstk_alloc_thread_stack`, `shstk_release`, `set_shstk_base`, `get_shstk_base`, `set_active_shstk`, `is_shstk_enabled` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_USER_CFI` select variants.

## Dependencies
- Explicit includes: `linux/types.h`, `linux/prctl.h`, `linux/errno.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_USER_CFI`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_USER_CFI` is enabled and the corresponding RISC-V code paths are compiled or exercised.
