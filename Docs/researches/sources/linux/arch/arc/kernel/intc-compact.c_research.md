# Research: sources/linux/arch/arc/kernel/intc-compact.c

## Purpose
Implements the ARCompact in-core interrupt controller and its irqdomain bridge.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Early init optionally marks Timer0 as a high-priority level-2 IRQ and masks all lines. Runtime callbacks manipulate `AUX_IENABLE`, and the file exports an ARCompact-specific `arch_local_irq_enable()` when two interrupt levels are enabled.

## Dependencies
- Includes: <linux/interrupt.h>, <linux/module.h>, <linux/of.h>, <linux/irqdomain.h>, <linux/irqchip.h>, <asm/irq.h>

## Integration Points
Used on ARCompact builds as both early interrupt setup and the root irqchip registered from device tree.

## Risks
ARCompact has nontrivial semantics around nested level-1/level-2 interrupts. The custom local-IRQ-enable logic exists specifically to avoid priority inversion and context corruption.

## Test/Build Signals
Covered by ARCompact boot and interrupt traffic, especially configurations with `CONFIG_ARC_COMPACT_IRQ_LEVELS`.
