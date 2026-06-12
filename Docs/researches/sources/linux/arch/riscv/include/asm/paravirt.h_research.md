# Research: sources/linux/arch/riscv/include/asm/paravirt.h

## Purpose
Provides RISC-V platform or firmware-facing definitions for `paravirt.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `pv_time_init`.
- Notable constants or macros include `_ASM_RISCV_PARAVIRT_H`, `pv_time_init`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `pv_time_init` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_PARAVIRT` select variants.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_PARAVIRT`.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_PARAVIRT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
