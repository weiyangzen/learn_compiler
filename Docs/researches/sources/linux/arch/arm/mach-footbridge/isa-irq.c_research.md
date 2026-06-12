# Research: sources/linux/arch/arm/mach-footbridge/isa-irq.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-footbridge`.

## Important APIs/Data Structures
Primary routines: `isa_mask_pic_lo_irq`, `isa_ack_pic_lo_irq`, `isa_unmask_pic_lo_irq`, `isa_mask_pic_hi_irq`, `isa_ack_pic_hi_irq`, `isa_unmask_pic_hi_irq`, `isa_irq_handler`, `isa_init_irq`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/ioport.h`, `linux/interrupt.h`, `linux/list.h`, `linux/init.h`, `linux/io.h`, `linux/spinlock.h`, `asm/mach/irq.h`, `mach/hardware.h`, `asm/hardware/dec21285.h`, `asm/irq.h`, `asm/mach-types.h`, `common.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-footbridge` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `isa_mask_pic_lo_irq`, `isa_ack_pic_lo_irq`, `isa_unmask_pic_lo_irq`, `isa_mask_pic_hi_irq`, `isa_ack_pic_hi_irq`, `isa_unmask_pic_hi_irq`, `isa_irq_handler`, `isa_init_irq` when those symbols are referenced from other files or callback tables.

## Risks
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
