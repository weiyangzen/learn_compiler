# Research: sources/linux/drivers/irqchip/irq-rda-intc.c

## Purpose
This file implements the RDA8810PL SoC interrupt controller as a simple 32-source root irqchip.

## Important APIs/data structures
- `rda_intc_base` and `rda_irq_domain` hold the global MMIO base and root domain.
- `rda_intc_mask_irq()` and `rda_intc_unmask_irq()` write one-bit masks to `MASK_CLR` and `MASK_SET`.
- `rda_handle_irq()` reads `FINALSTATUS` and dispatches all pending bits.
- `rda_irq_map()` installs `rda_irq_chip` with `handle_level_irq`.

## Control flow
Initialization maps the controller registers, masks all 32 sources, creates a one-cell linear domain, and installs `rda_handle_irq()` as the CPU exception handler. At interrupt entry, the handler reads final status, repeatedly selects the highest set bit, calls `generic_handle_domain_irq()`, and clears the bit from the local copy.

## Dependencies
The driver depends on OF irqchip declaration, OF MMIO mapping, Linux IRQ domains, ARM exception IRQ entry support, and simple level-triggered IRQ flow.

## Integration points
The controller is matched by `rda,8810pl-intc`. Devices use one-cell interrupt specifiers into this root domain. Mask and unmask are direct hardware operations with no parent domain.

## Risks
The hardware is treated as level-triggered only; edge trigger requests are rejected by `rda_intc_set_type()`. If `irq_domain_create_linear()` fails, the MMIO mapping is unmapped but the requested resource from `of_io_request_and_map()` is not explicitly released here. The global singleton design assumes only one RDA INTC instance.

## Test/build signals
Build requires RDA platform irqchip support and OF. Runtime signals are successful mapping of `rda-intc`, all sources masked at boot, correct level interrupt dispatch for all 32 bits, and `-EINVAL` returned for unsupported edge trigger configurations.
