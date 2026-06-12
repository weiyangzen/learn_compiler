# Research: sources/linux/arch/riscv/include/asm/suspend.h

## Purpose
Provides RISC-V architecture-specific definitions for `suspend.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `__cpu_suspend_enter`, `cpu_suspend`, `__cpu_resume_enter`, `suspend_save_csrs`, `suspend_restore_csrs`, `swsusp_arch_suspend`.
- Key types or ABI containers include `struct suspend_context`, `struct pt_regs`.
- Notable constants or macros include `_ASM_RISCV_SUSPEND_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__cpu_suspend_enter`, `cpu_suspend`, `__cpu_resume_enter`, `suspend_save_csrs`, `suspend_restore_csrs`, `swsusp_arch_suspend` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU` select variants.

## Dependencies
- Explicit includes: `asm/ptrace.h`.
- Compile-time behavior is gated by `CONFIG_MMU`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `suspend.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `suspend.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU` is enabled and the corresponding RISC-V code paths are compiled or exercised.
