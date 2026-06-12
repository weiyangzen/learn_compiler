# Research: sources/linux/drivers/irqchip/irq-sl28cpld.c

## Purpose
This file provides an interrupt-controller driver for the Kontron SL28 CPLD. It uses the regmap IRQ framework to expose eight interrupt lines from CPLD interrupt enable and pending registers.

## Important APIs/Data Structures
`sl28cpld_irqs` defines eight one-bit IRQ lines in one register. `struct sl28cpld_intc` stores the parent regmap, a dynamically filled `regmap_irq_chip`, and returned `regmap_irq_chip_data`. Register offsets are `INTC_IE` for interrupt enable and `INTC_IP` for pending/status/ack.

## Control Flow
`sl28cpld_intc_probe()` requires a parent device, obtains its regmap, reads the platform IRQ, and reads the child `reg` property as the base offset inside the CPLD register map. It fills the `regmap_irq_chip` fields and registers it with `devm_regmap_add_irq_chip_fwnode()` using shared oneshot parent interrupt flags.

## Dependencies
The driver depends on a parent MFD/regmap device, platform IRQ discovery, device properties, and the regmap IRQ helper implementation for masking, status, ack, and child domain creation.

## Integration Points
The OF match string is `kontron,sl28cpld-intc`. Consumers use the regmap-created fwnode IRQ domain under this platform device. The register base comes from the child node `reg` property rather than a directly mapped MMIO resource.

## Risks
Probe fails if the parent regmap is missing or the child `reg` property is absent. All eight IRQs share one parent line, so incorrect parent IRQ flags or CPLD ack semantics can affect every child interrupt. The driver delegates most behavior to regmap IRQ, so debugging requires inspecting regmap configuration.

## Test/Build Signals
This is a loadable platform driver via `module_platform_driver`. Build signals include the OF device table and module metadata. Runtime validation is successful regmap IRQ registration and correct mask/pending behavior for all eight lines.
