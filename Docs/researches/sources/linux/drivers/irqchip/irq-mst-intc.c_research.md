# Research: sources/linux/drivers/irqchip/irq-mst-intc.c

## Purpose
This file implements the MStar interrupt controller shim that maps a range of interrupt lines onto a parent GIC. It handles mask, unmask, optional EOI, polarity inversion, and suspend/resume restoration of polarity settings.

## Important APIs/Data Structures
`struct mst_intc_chip_data` stores register base, lock, parent IRQ range start, number of IRQs, no-EOI flag, and optional PM list state. `mst_intc_chip` delegates parent state, affinity, vCPU affinity, and retrigger while programming local mask/EOI/polarity registers.

## Control Flow
`mst_intc_of_init()` finds the parent domain, reads `mstar,irqs-map-range`, maps registers, stores range metadata, creates a hierarchical domain, and adds the instance to a PM list when sleep support is enabled. Allocation validates GIC-style three-cell specs, rejects PPIs, maps child hwirqs to parent SPI numbers by adding `irq_start`, forces the parent type to level-high, and assigns local chip data. Type changes set or clear `INTC_REV_POLARITY` for low/falling inputs and then set the parent type to level-high.

## Dependencies
It depends on OF irqchip initialization, hierarchical irqdomains, GIC-style interrupt specs, raw spinlocks, syscore PM, and parent irqchip delegation helpers.

## Integration Points
The compatible is `"mstar,mst-intc"`. Device tree supplies the parent mapping range and may set `"mstar,intc-no-eoi"` to suppress local EOI writes.

## Risks
The child spec must be a SPI-style three-cell spec, and hwirq bounds are enforced in translation but allocation directly uses `fwspec->param[1]`. PM restoration only saves polarity registers, not mask state. The parent is always level-high because local hardware latches edge and polarity.

## Test/Build Signals
Signals include correct parent SPI offset, polarity inversion behavior for active-low/falling requests, no-EOI variant behavior, and suspend/resume restoring all polarity words.
