# Research: sources/linux/drivers/irqchip/irq-loongson-htpic.c

## Purpose
This file implements the Loongson HyperTransport PIC bridge for legacy i8259-style interrupts. It maps the HTPIC register block, initializes an i8259 IRQ domain, and installs chained handlers on up to four parent interrupt lines so pending HT PIC bits are forwarded into the legacy domain.

## Important APIs/Data Structures
The central state is `struct loongson_htpic`, holding the MMIO `base` and the i8259 `irq_domain`. `htpic_irq_dispatch()` is the chained handler. `htpic_reg_init()` masks all HT vectors, clears pending status, and enables the first 16 vectors. The syscore object `htpic_syscore` restores register programming on resume.

## Control Flow
`htpic_of_init()` rejects duplicate controllers, allocates state, maps registers with `of_iomap()`, creates the i8259 domain through `__init_i8259_irqs()`, parses parent interrupts with `irq_of_parse_and_map()`, initializes hardware, then attaches `htpic_irq_dispatch()` to each parent. At interrupt time, the dispatcher reads pending bits, writes the same value back to acknowledge all at once, reports a spurious interrupt if no bit is active, and calls `generic_handle_domain_irq()` for valid bits 0-15.

## Dependencies
The driver depends on OF address/IRQ parsing, Linux chained IRQ helpers, syscore resume hooks, MMIO accessors, and the MIPS i8259 initialization helper from `<asm/i8259.h>`.

## Integration Points
It is registered by `IRQCHIP_DECLARE(loongson_htpic, "loongson,htpic-1.0", htpic_of_init)`. Downstream legacy devices resolve through the i8259 domain rather than a custom HTPIC domain.

## Risks
Only one global HTPIC instance is supported. Pending bits above 15 are treated as spurious and stop dispatch. Acking all pending bits at once avoids interrupt floods but can hide per-line sequencing bugs if hardware semantics change.

## Test/Build Signals
Build coverage requires `CONFIG_IRQCHIP` and Loongson OF platform data. Runtime signals include successful mapping of parent IRQs, i8259 domain creation, no repeated spurious reports, and resume preserving the enabled 16-vector setup.
