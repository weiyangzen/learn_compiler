# Research: sources/linux/arch/arc/kernel/irq.c

## Purpose
Connects ARC low-level interrupt entry code to the generic Linux IRQ subsystem.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
`init_IRQ()` initializes the irqchip tree and lets platform or machine code request per-CPU IRQs after slab is live. `arch_do_IRQ()` wraps a hardware IRQ number in `irq_enter/exit` and routes it through `generic_handle_domain_irq()`.

## Dependencies
- Includes: <linux/interrupt.h>, <linux/irqchip.h>, <asm/mach_desc.h>, <asm/irq_regs.h>, <asm/smp.h>

## Integration Points
Called directly by assembly entry paths and depends on irqdomains having been created by the ARC irqchip drivers.

## Risks
The file is small but central: wrong domain assumptions or register bookkeeping break all interrupt delivery.

## Test/Build Signals
Always exercised on any interrupt-capable ARC system.
