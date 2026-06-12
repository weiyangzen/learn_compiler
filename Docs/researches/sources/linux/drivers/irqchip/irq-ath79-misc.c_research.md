# Research: sources/linux/drivers/irqchip/irq-ath79-misc.c

## Purpose
`irq-ath79-misc.c` implements the Atheros/Qualcomm AR71xx, AR724x, and AR913x MISC interrupt controller. It fans a single parent interrupt into 32 child interrupt lines and exposes the performance counter interrupt through `get_c0_perfcount_int()`.

## Important APIs/Data Structures
- `ath79_misc_irq_handler()` is the chained parent handler.
- `ath79_misc_irq_chip` supplies mask, unmask, and SoC-specific ack or mask-ack callbacks.
- `misc_irq_domain_ops` maps one-cell DT interrupt specifiers to child IRQs.
- `ath79_perfcount_irq` caches the mapped Linux virq for hardware line 5.

## Control Flow
Initialization maps the parent IRQ, maps the register block, creates a 32-entry linear domain, disables and clears all MISC sources, maps the performance counter line, then installs the chained handler. Runtime handling reads status and enable registers, reports spurious parents with no pending bits, and dispatches each set bit through `generic_handle_domain_irq()`.

## Dependencies
This driver depends on OF address/IRQ parsing, irq domains, chained IRQ helpers, raw MMIO access, and MIPS time code that imports `get_c0_perfcount_int()`.

## Integration Points
DT compatible strings `qca,ar7100-misc-intc` and `qca,ar7240-misc-intc` select the ack behavior. Child device interrupts bind through the one-cell irq domain.

## Risks
The file mutates the global `ath79_misc_irq_chip` during init, so mixed-compatible use would be unsafe. Error paths after `of_iomap()` do not unmap. Ack semantics differ by SoC and are easy to regress.

## Test/Build Signals
Build coverage comes from irqchip and ATH79/MIPS configurations. Runtime signals include successful parent IRQ mapping, creation of the `MISC` domain, no spurious parent interrupt logs, and a valid performance counter virq.
