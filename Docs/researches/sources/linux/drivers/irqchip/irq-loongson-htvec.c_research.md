# Research: sources/linux/drivers/irqchip/irq-loongson-htvec.c

## Purpose
This driver supports the Loongson HyperTransport interrupt vector controller. It exposes HT vector bits as an IRQ domain, dispatches pending vectors from up to eight parent lines, and provides OF and ACPI initialization paths used in the Loongson interrupt cascade.

## Important APIs/Data Structures
`struct htvec` stores parent count, MMIO base, `htvec_domain`, a raw spinlock, and saved enable registers. `htvec_irq_chip` implements mask, unmask, and ack. `htvec_domain_ops` allocates onecell-translated hwirqs and assigns `handle_edge_irq`. ACPI helpers call into PCH PIC and PCH MSI setup through declarations in `irq-loongson.h`.

## Control Flow
`htvec_init()` allocates state, maps the register range, creates a linear domain sized as `32 * num_parents`, resets mask/cause registers, and installs `htvec_irq_dispatch()` on each parent IRQ. The dispatcher scans one status register per parent, forwards set bits into the domain, and marks no handled bit as spurious. Mask and unmask update the corresponding enable register under `htvec_lock`; ack writes the bit to the cause register. OF setup parses resources and parent IRQs, while ACPI setup allocates a fwnode from the MADT address and maps cascade entries from the parent domain.

## Dependencies
It uses OF, ACPI MADT parsing, hierarchical irqdomains, chained IRQ helpers, syscore suspend/resume, and the Loongson cascade APIs in `irq-loongson.h`.

## Integration Points
OF registration uses `"loongson,htvec-1.0"`. In ACPI mode, `htvec_acpi_init()` is normally called by LIOINTC setup, then parses BIO PIC and MSI PIC MADT tables to create PCH child domains.

## Risks
`htvec_priv` is global and assumes a single active controller. OF initialization does not explicitly reject zero parent IRQs before calling `htvec_init()`. ACPI fwnode cleanup only happens on initialization failure.

## Test/Build Signals
Build signals include ACPI and OF variants compiling. Runtime checks are correct vector count, edge IRQ handling, PCH child domain creation from MADT, and suspend/resume preserving enable registers.
