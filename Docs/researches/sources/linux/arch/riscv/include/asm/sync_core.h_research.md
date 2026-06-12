# Research: sources/linux/arch/riscv/include/asm/sync_core.h

## Purpose
Provides RISC-V architecture-specific definitions for `sync_core.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `sync_core_before_usermode`, `prepare_sync_core_cmd`.
- Key types or ABI containers include `struct mm_struct`.
- Notable constants or macros include `_ASM_RISCV_SYNC_CORE_H`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `sync_core_before_usermode`, `prepare_sync_core_cmd` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_SMP` select variants.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_SMP`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `sync_core.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `sync_core.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_SMP` is enabled and the corresponding RISC-V code paths are compiled or exercised.
