# Research: sources/linux/arch/arm/mach-dove/irq.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-dove`.

## Important APIs/Data Structures
Primary routines: `dove_legacy_handle_irq`, `dove_init_irq`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/irq.h`, `linux/io.h`, `asm/exception.h`, `plat/irq.h`, `plat/orion-gpio.h`, `pm.h`, `bridge-regs.h`, `common.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `dove_legacy_handle_irq`, `dove_init_irq` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
