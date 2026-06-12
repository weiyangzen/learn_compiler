# Research: sources/linux/drivers/irqchip/spear-shirq.c

## Purpose
This file implements the SPEAr shared IRQ layer for SPEAr300/310/320 SoCs. It splits shared parent interrupt status bits into legacy child virqs.

## Important APIs/Data Structures
`struct spear_shirq` describes each shared block: base, status/mask registers, status mask, child virq base, IRQ count, bit offset, and irqchip. `shirq_chip` provides mask/unmask for blocks with writable enable masks, while some SPEAr310/320 blocks use `dummy_irq_chip`.

## Control Flow
Variant init calls `shirq_init()` with a block array. It maps registers, totals child IRQs, allocates descriptors, creates a legacy domain, assigns base addresses and virq bases to each block, maps each parent IRQ, and registers chained handlers. The handler reads the block status register, masks and shifts it, then dispatches each pending child virq with `generic_handle_irq()`.

## Dependencies
The driver depends on OF MMIO/IRQ helpers, legacy IRQ descriptor allocation, legacy irqdomain creation, chained IRQ handling, and raw spinlocks for mask updates.

## Integration Points
Compatible strings are `st,spear300-shirq`, `st,spear310-shirq`, and `st,spear320-shirq`. Each variant has a hard-coded block layout and expects matching parent IRQ ordering in firmware.

## Risks
The driver uses legacy virq allocation rather than modern hierarchical domains. Some blocks use `dummy_irq_chip`, so masking support depends on variant data. Failure after descriptor allocation relies on manual cleanup. Parent IRQ order must match block array order.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes per-variant block layouts, mask/unmask on SPEAr300, dummy-chip shared blocks on SPEAr310/320, and child virq dispatch from each parent IRQ.
