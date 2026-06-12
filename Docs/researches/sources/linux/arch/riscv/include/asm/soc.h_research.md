# Research: sources/linux/arch/riscv/include/asm/soc.h

## Purpose
Provides RISC-V platform or firmware-facing definitions for `soc.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `soc_early_init`.
- Key types or ABI containers include `struct of_device_id`.
- Notable constants or macros include `_ASM_RISCV_SOC_H`, `SOC_EARLY_INIT_DECLARE`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `soc_early_init` to fold RISC-V policy directly into the call site.

## Dependencies
- Explicit includes: `linux/of.h`, `linux/linkage.h`, `linux/types.h`.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
