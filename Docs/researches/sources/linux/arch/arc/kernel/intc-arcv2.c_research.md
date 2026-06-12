# Research: sources/linux/arch/arc/kernel/intc-arcv2.c

## Purpose
Implements the ARCv2 in-core interrupt controller setup and irqdomain integration.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Early init programs IRQ autosave behavior, default priorities, and private IRQ masking. The irqchip callbacks mask/unmask/enable individual lines, while `init_onchip_IRQ()` creates the root irqdomain and pre-maps special interrupts such as IPI and softirq.

## Dependencies
- Includes: <linux/interrupt.h>, <linux/module.h>, <linux/of.h>, <linux/irqdomain.h>, <linux/irqchip.h>, <asm/irq.h>

## Integration Points
Called from `setup_processor()` for per-CPU early programming and later from device-tree irqchip initialization via `IRQCHIP_DECLARE`.

## Risks
Priority programming and IRQ-save policy affect all interrupt entry semantics. Private-versus-common IRQ handling must align with MCIP/IDU expectations.

## Test/Build Signals
Exercised on ARCv2 builds during early boot and all later interrupt dispatch.
