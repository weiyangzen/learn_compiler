# Research: sources/linux/drivers/sh/intc/irqdomain.c

## Purpose
Provides irqdomain support for SH INTC vectored interrupts, translating hardware event vectors into Linux IRQ numbers.

## Important APIs/Data Structures
Defines `intc_evt_xlate`, `intc_evt_ops`, and `intc_irq_domain_init`.

## Control Flow
The xlate callback requires at least one interrupt specifier, converts the event vector with `evt2irq`, and returns `IRQ_TYPE_NONE`. Domain initialization compares the first and last vector-derived IRQs: if they form a zero-based contiguous range, it creates a linear domain; otherwise it creates a tree domain.

## Dependencies
Depends on Linux irqdomain APIs, `<linux/sh_intc.h>` vector descriptors, and the architecture-provided `evt2irq` mapping.

## Integration Points
Called by `register_intc_controller` before vectors are associated. `core.c` later associates each Linux IRQ with the created domain.

## Risks
The linear-domain optimization is deliberately restricted to zero-based contiguous IRQs because generic linear domains assume that shape. Incorrect vector ordering or sparse vectors force tree domains. `BUG_ON(!d->domain)` makes domain allocation failure fatal in early init.

## Test/Build Signals
Build with `CONFIG_SH_INTC`. Runtime coverage should include both contiguous zero-based vector tables and sparse/nonzero vector tables, plus device-tree style xlate calls with valid and too-short interrupt specifiers.
