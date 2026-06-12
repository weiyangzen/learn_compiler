# Research: sources/linux/drivers/irqchip/irq-mscc-ocelot.c

## Purpose
This driver supports Microsemi/Microchip VCoreIII ICPU interrupt controllers for Ocelot, Serval, Luton, and Jaguar2. It exposes SoC-specific interrupt counts and register layouts through a generic-chip domain and demultiplexes a single parent IRQ.

## Important APIs/Data Structures
`struct chip_props` describes register offsets, feature flags, and number of IRQs for each SoC. `ocelot_irq_unmask()` handles trigger-aware sticky-bit clearing before enabling. `ocelot_irq_handler()` reads the interrupt identification register and dispatches pending hwirqs.

## Control Flow
`vcoreiii_irq_init()` parses the parent IRQ, creates a linear domain, allocates a generic chip, maps the MMIO base, configures ack/mask/unmask callbacks depending on trigger-register support, masks and acknowledges all interrupts, performs extra Luton-style init when needed, stores chip properties in domain host data, and chains the parent handler. The handler reads `INTR_IDENT(0)`, dispatches highest set bits until empty, and exits the chained context.

## Dependencies
It depends on OF irqchip declaration, irqdomain generic chips, chained IRQ helpers, MMIO accessors, and SoC-specific register property tables embedded in the driver.

## Integration Points
The file declares separate compatibles for `"mscc,ocelot-icpu-intr"`, `"mscc,serval-icpu-intr"`, `"mscc,luton-icpu-intr"`, and `"mscc,jaguar2-icpu-intr"`, all feeding the shared initializer with different `chip_props`.

## Risks
Generic chip host data is repurposed to hold `chip_props`, so callbacks must access it through `data->domain->host_data`. Trigger register replication assumptions are encoded in `ocelot_irq_unmask()`. No explicit iounmap cleanup happens after successful init, as expected for early irqchip setup.

## Test/Build Signals
Signals include correct register offsets per compatible, sticky-bit clearing before edge unmask, parent IRQ demux, and initial mask/ack clearing all stale interrupts.
