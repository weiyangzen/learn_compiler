# Research: sources/linux/arch/arm/mach-footbridge/common.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-footbridge`.

## Important APIs/Data Structures
Primary routines: `dc21285_get_irq`, `dc21285_handle_irq`, `early_fclk`, `parse_tag_memclk`, `fb_mask_irq`, `fb_unmask_irq`, `__fb_init_irq`, `footbridge_init_irq`, `footbridge_map_io`, `footbridge_restart`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/module.h`, `linux/types.h`, `linux/mm.h`, `linux/ioport.h`, `linux/list.h`, `linux/init.h`, `linux/io.h`, `linux/spinlock.h`, `linux/dma-direct.h`, `video/vga.h`, `asm/page.h`, `asm/irq.h`, and 10 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-footbridge` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `dc21285_get_irq`, `dc21285_handle_irq`, `early_fclk`, `parse_tag_memclk`, `fb_mask_irq`, `fb_unmask_irq`, `footbridge_init_irq`, `footbridge_map_io`, and 1 more. when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
