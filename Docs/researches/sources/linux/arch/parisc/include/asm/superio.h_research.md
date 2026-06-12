# Research: sources/linux/arch/parisc/include/asm/superio.h

## Purpose
Defines the register map, IRQ routing constants, and discovery helpers for National Semiconductor SuperIO devices on PA-RISC systems.

## Important APIs/Data Structures
Notable data structures include `superio_device`. Key callable interfaces are `superio_fixup_irq`. Important macros/constants include `_PARISC_SUPERIO_H`, `IC_PIC1`, `IC_PIC2`, `SIO_CR`, `SIO_ACPIBAR`, `SIO_FDCBAR`, `SIO_SP1BAR`, `SIO_SP2BAR`, `SIO_PPBAR`, `TRIGGER_1`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Dependencies are mostly architectural convention and nearby PA-RISC source files rather than direct include relationships within this file.

## Integration Points
This header integrates with PCI device discovery, iosapic IRQ fixups, and SuperIO-aware legacy device support. The exported `superio_fixup_irq()` hook is the main outward link from the definitions here into runtime platform setup.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
