# Research: sources/linux/drivers/irqchip/irq-mtk-sysirq.c

## Purpose
This file implements the MediaTek SYSIRQ polarity controller. It provides a hierarchical domain above the GIC and uses one or more interrupt polarity register banks to invert active-low and falling-edge requests before forwarding high/rising types to the parent.

## Important APIs/Data Structures
`struct mtk_sysirq_chip_data` stores a lock, mapped INT_POL bases, word counts per base, and lookup arrays mapping each hwirq to its register bank and word. `mtk_sysirq_chip` delegates parent mask/unmask/eoi/retrigger/affinity and implements `mtk_sysirq_set_type()`.

## Control Flow
`mtk_sysirq_of_init()` finds the parent domain, counts MMIO regions, maps each region, computes total polarity bits, builds fast lookup arrays, creates a hierarchical domain, and initializes the lock. Allocation validates GIC-style three-cell SPI specs, rejects PPIs, assigns hwirq/chip data, and allocates the parent with the same spec but parent fwnode. Type setting finds the correct polarity word, sets the inversion bit for low/falling requests while rewriting parent type to high/rising, clears it otherwise, and calls the parent set_type under the same lock.

## Dependencies
It depends on OF address parsing, hierarchical irqdomains, GIC-style fwspecs, raw spinlocks, parent irqchip delegation helpers, and MMIO accessors.

## Integration Points
Registered by `IRQCHIP_DECLARE(mtk_sysirq, "mediatek,mt6577-sysirq", mtk_sysirq_of_init)`. Downstream devices describe GIC-like interrupts but route through SYSIRQ to gain polarity conversion.

## Risks
The lookup construction assumes hwirqs densely cover all bits across mapped INT_POL regions. Type setting does not reject unsupported sense values before parent call, and hwirq bounds rely on domain size and allocation paths.

## Test/Build Signals
Signals include multiple INT_POL region mapping, low/falling inversion bit writes, parent type receiving high/rising equivalents, and allocation rejecting PPI-style specs.
