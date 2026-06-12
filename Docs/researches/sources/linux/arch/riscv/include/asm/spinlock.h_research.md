# Research: sources/linux/arch/riscv/include/asm/spinlock.h

## Purpose
Provides RISC-V architecture-specific definitions for `spinlock.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `DECLARE_STATIC_KEY_TRUE`.
- Notable constants or macros include `__ASM_RISCV_SPINLOCK_H`, `_Q_PENDING_LOOPS`, `__no_arch_spinlock_redefine`, `SPINLOCK_BASE_DECLARE`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `DECLARE_STATIC_KEY_TRUE` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_QUEUED_SPINLOCKS`, `CONFIG_RISCV_COMBO_SPINLOCKS`, `CONFIG_RISCV_QUEUED_SPINLOCKS` select variants.

## Dependencies
- Explicit includes: `asm/ticket_spinlock.h`, `asm/qspinlock.h`, `asm/jump_label.h`, `asm/qrwlock.h`.
- Compile-time behavior is gated by `CONFIG_QUEUED_SPINLOCKS`, `CONFIG_RISCV_COMBO_SPINLOCKS`, `CONFIG_RISCV_QUEUED_SPINLOCKS`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `spinlock.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `spinlock.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_QUEUED_SPINLOCKS`, `CONFIG_RISCV_COMBO_SPINLOCKS`, `CONFIG_RISCV_QUEUED_SPINLOCKS` is enabled and the corresponding RISC-V code paths are compiled or exercised.
