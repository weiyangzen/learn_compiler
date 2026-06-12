# Research: sources/linux/arch/arm/mach-footbridge/ebsa285-pci.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-footbridge`.

## Important APIs/Data Structures
Primary routines: `ebsa285_map_irq`, `ebsa285_init_pci`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/kernel.h`, `linux/pci.h`, `linux/init.h`, `asm/irq.h`, `asm/mach/pci.h`, `asm/mach-types.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-footbridge` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `ebsa285_map_irq`, `ebsa285_init_pci` when those symbols are referenced from other files or callback tables.

## Risks
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
