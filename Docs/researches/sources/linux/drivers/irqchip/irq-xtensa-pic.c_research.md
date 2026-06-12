# Research: sources/linux/drivers/irqchip/irq-xtensa-pic.c

## Purpose
This file implements the built-in Xtensa programmable interrupt controller. It provides the root domain and basic mask/unmask/ack/retrigger operations for Xtensa interrupts.

## Important APIs/Data Structures
`xtensa_irq_chip` is the core irqchip with mask, unmask, ack, and software retrigger callbacks. `xtensa_irq_domain_ops` uses a PIC-specific xlate wrapper and shared `xtensa_irq_map()` for mapping. The xlate function accepts one- or two-cell bindings through shared Xtensa helper logic.

## Control Flow
DT init creates a linear root domain sized by `NR_IRQS`, while legacy init creates a legacy domain from IRQ 1. Both set the resulting root domain as the default. Mask/unmask update the Xtensa `intenable` special register. Ack writes the hwirq bit to `intclear`. Retrigger writes only software interrupt bits to `intset`.

## Dependencies
The driver depends on Xtensa special-register helpers, shared irqchip Xtensa helper APIs, irqdomain, and optional OF discovery.

## Integration Points
Compatible string is `cdns,xtensa-pic`. Architecture code may call `xtensa_pic_init_legacy()` when no DT controller is present.

## Risks
Retrigger is valid only for software interrupt types and warns otherwise. The driver directly updates `intenable` without a per-CPU cache, so callers must use it in contexts consistent with Xtensa interrupt control.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes default domain setup, one/two-cell translation, mask/unmask special-register writes, and software retrigger behavior.
