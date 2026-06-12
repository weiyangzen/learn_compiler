# Research: sources/linux/drivers/gpio/gpio-sifive.c

## Purpose
`gpio-sifive.c` implements SiFive GPIO controllers with generic GPIO data/direction handling and hierarchical interrupt support, where each GPIO line has a parent IRQ.

## Important APIs/data structures
`struct sifive_gpio` stores the MMIO base, `gpio_generic_chip`, regmap, enabled IRQ bitmap, per-line trigger type, and per-line parent IRQ numbers. Register constants cover input/output, enable, pending, and XOR registers. `sifive_gpio_irqchip` delegates mask/unmask/eoi/wake/affinity to parent IRQ chips while managing GPIO interrupt enable and pending bits locally.

## Control flow
Probe maps MMIO, creates a no-lock regmap, scans optional platform IRQs up to 32 lines, obtains the parent IRQ domain from the first IRQ, initializes a generic GPIO chip, disables all GPIO interrupt enables, fills gpiochip metadata, and registers a hierarchical gpio IRQ chip. IRQ enable switches the line to input, clears all sticky pending registers for the line, marks the line enabled, and writes enable bits matching the configured trigger. IRQ disable clears the enable state and disables the parent. EOI clears all pending registers and then signals parent EOI. `child_to_parent_hwirq()` maps each child line to the hardware IRQ number of its recorded parent IRQ.

## Dependencies
The driver depends on platform MMIO resources, per-line platform IRQ resources, regmap MMIO, generic GPIO helpers, hierarchical IRQ domains, and gpiolib IRQ resource helpers.

## Integration points
OF compatibles include `sifive,gpio0` and `sifive,fu540-c000-gpio`. The gpiochip exposes as many lines as valid IRQ resources were found, up to 32. IRQ handling integrates with the parent domain rather than using a chained shared handler.

## Risks
At least one parent IRQ is mandatory, and the driver assumes all parent IRQs belong to the same domain. GPIO count is inferred from available IRQ resources, so missing IRQ entries reduce exposed GPIO lines. `sifive_gpio_irq_set_type()` stores whatever trigger bits are requested and relies on enable programming to map them to hardware IE registers. The regmap has locking disabled, relying on the generic GPIO lock guard.

## Test/build signals
Build coverage should include regmap MMIO and hierarchical IRQ support. Runtime checks include probe failure when no IRQs exist, GPIO get/set/direction via generic helpers, per-line interrupt trigger configuration for rise/fall/high/low, parent IRQ affinity forwarding, sticky pending clear on enable/eoi, and correct child-to-parent IRQ mapping.
