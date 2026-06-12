# Research: sources/linux/drivers/irqchip/irq-renesas-rza1.c

## Purpose
This driver supports the Renesas RZ/A1 IRQC, an eight-line hierarchical controller that configures local IRQ sense and forwards interrupts to a parent GIC.

## Important APIs/data structures
- `struct rza1_irqc_priv` stores the device, MMIO base, irq chip, hierarchy domain, and parsed parent interrupt-map entries.
- `rza1_irqc_set_type()` writes per-line sense bits in `ICR1`.
- `rza1_irqc_eoi()` clears pending bits in `IRQRR` and then EOIs the parent.
- `rza1_irqc_parse_map()` validates and caches DT `interrupt-map` parent specifiers.

## Control flow
Probe maps the register block, finds the parent GIC domain, parses the interrupt map to cache each child-to-parent mapping, initializes a hierarchical irq chip, and creates an eight-entry child domain. Allocation sets the child hwirq/chip and forwards allocation to the parent using the cached GIC specifier. EOI clears the local request bit when present before passing EOI to the parent chip.

## Dependencies
The code depends on OF interrupt-map parsing, hierarchical IRQ domains, GIC binding constants, platform devices, and MMIO accessors for 16-bit registers.

## Integration points
The platform driver matches `renesas,rza1-irqc` and registers at `postcore_initcall()`. It is a child of the GIC domain and uses the DT interrupt map as the authoritative mapping between local IRQ numbers and parent interrupts.

## Risks
`rza1_irqc_parse_map()` requires interrupt-map entries to appear in exact ascending child order and to target the detected GIC node. It does not implement a `.free` domain op, relying on generic hierarchy lifetime. Unsupported level-high trigger requests are rejected because hardware supports level-low and edges.

## Test/build signals
Runtime signals are successful parent domain discovery, valid interrupt-map parsing for all eight lines, correct `ICR1` sense writes, and local pending-bit clearing in `IRQRR` during EOI.
