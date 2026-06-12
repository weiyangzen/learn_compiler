# Research: sources/linux/drivers/irqchip/irq-loongson-pch-lpc.c

## Purpose
This driver handles the Loongson PCH LPC interrupt controller, a legacy i8259-compatible 16-line block hanging below PCH PIC. It creates static 1:1 mappings for IRQs 0-15 and dispatches enabled LPC status bits from a single parent interrupt.

## Important APIs/Data Structures
`struct pch_lpc` stores MMIO base, legacy domain, spinlock, and saved control/enable/polarity registers. `pch_lpc_irq_chip` implements mask, unmask, ack, and level polarity selection. `pch_lpc_domain_ops` maps hwirqs through `pch_lpc_map()` and translates twocell firmware specs.

## Control Flow
`pch_lpc_init()` allocates state, maps the register window, rejects an all-ones disabled state, creates a legacy domain with 16 fixed mappings, resets control/enable/clear registers, installs `lpc_irq_dispatch()` on the parent, saves the domain fwnode globally, and registers syscore suspend/resume. The dispatcher intersects `LPC_INT_ENA` and `LPC_INT_STS`, reports spurious if empty, and forwards each set bit. OF setup obtains resource and parent IRQ from the node. ACPI setup creates a named fwnode, builds a parent fwspec using `GSI_MIN_PCH_IRQ`, and calls the shared initializer.

## Dependencies
It relies on irqdomains, Loongson cascade declarations, OF and ACPI MADT structures, syscore hooks, chained IRQ helpers, and raw MMIO access.

## Integration Points
The OF compatible is `"loongson,ls7a-lpc"`. ACPI initialization is exported as `pch_lpc_acpi_init()` and is called from PCH PIC ACPI cascade parsing.

## Risks
`pch_lpc_priv` and `pch_lpc_handle` are singletons. The comment says 18 clear bits while the domain exposes 16. `lpc_irq_set_type()` ignores non-level requests rather than failing, so firmware type mistakes may silently inherit defaults.

## Test/Build Signals
Useful signals are valid parent mapping, no disabled all-ones register state, correct static IRQ 0-15 mappings, level polarity behavior, and syscore resume restoring LPC control registers.
