# Research: sources/linux/drivers/irqchip/irq-crossbar.c

## Purpose
This file implements the Texas Instruments IRQ crossbar, a hierarchical router that maps SoC interrupt sources onto available parent GIC SPI lines. It is not a leaf interrupt controller; it programs routing and delegates handling to the parent.

## Important APIs/Data Structures
`struct crossbar_device` stores the global crossbar state: lock, maximum IRQs/sources, safe-map value, IRQ allocation map, register offsets, MMIO base, and width-specific write callback. `crossbar_chip` forwards mask, unmask, EOI, retrigger, type, and optional affinity to the parent.

## Control Flow
Init validates the parent domain, parses crossbar limits and reserved/skipped IRQ properties, computes sparse register offsets, initializes non-reserved/non-skipped routes to the safe map, and creates a hierarchical domain. Allocation reserves a free GIC SPI slot, allocates the parent interrupt, writes the source route into the crossbar register, and installs the forwarding chip on the child virq.

## Dependencies
It depends on OF properties `ti,max-crossbar-sources`, `ti,max-irqs`, `ti,reg-size`, optional `ti,irqs-reserved`, `ti,irqs-skip`, and `ti,irqs-safe-map`, plus hierarchical IRQ domains and GIC-style fwspecs.

## Integration Points
It binds `ti,irq-crossbar`. Child interrupt specifiers are GIC-compatible SPI specifiers, and the parent domain must be an OF-backed IRQ domain.

## Risks
The driver uses one global `cb`, so it assumes a single crossbar instance. Allocation searches from the highest available parent IRQ down. Freeing uses `d->hwirq` after reset ordering that requires care when changing code.

## Test/Build Signals
Runtime signals include successful parent-domain lookup, no invalid reserved/skip entries, correct register-width writes, successful allocation of GIC SPIs, and reset of freed routes back to the safe map.
