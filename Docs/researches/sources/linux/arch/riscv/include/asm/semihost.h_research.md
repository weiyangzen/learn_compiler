# Research: sources/linux/arch/riscv/include/asm/semihost.h

## Purpose
Provides RISC-V platform or firmware-facing definitions for `semihost.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `smh_putc`.
- Key types or ABI containers include `struct uart_port`.
- Notable constants or macros include `_RISCV_SEMIHOST_H_`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `smh_putc` to fold RISC-V policy directly into the call site.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.
