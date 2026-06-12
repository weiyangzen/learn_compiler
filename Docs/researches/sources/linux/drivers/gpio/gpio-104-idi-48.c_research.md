# Research: sources/linux/drivers/gpio/gpio-104-idi-48.c

## Purpose
This driver exposes the ACCES 104-IDI-48 ISA digital input board as a 48-line input-only GPIO controller with per-line interrupt support.

## Important APIs/Data Structures
- `base[]` and `irq[]` module parameters identify each ISA board instance.
- `idi48_regmap_config` defines 8-bit I/O-port register access, readable/writable ranges, and precious interrupt status.
- `idi48_regmap_irqs[]` maps all 48 input lines into a single regmap IRQ chip.
- `gpio_regmap_config` describes the 48 GPIO inputs, names, register base, and custom mask translation.

## Control Flow
`idi_48_probe()` reserves the configured I/O range, maps it, initializes a regmap, creates a `regmap_irq_chip`, registers that chip on the configured shared IRQ, then registers a `gpio-regmap` GPIO controller backed by the regmap and IRQ domain.

## Dependencies
The file depends on ISA helpers, regmap, regmap IRQ, `gpio-regmap`, interrupt support, and module parameters. It uses I/O-port MMIO mode rather than platform firmware discovery.

## Integration Points
The driver is selected by `CONFIG_GPIO_104_IDI_48` and registered with `module_isa_driver_with_irq()`. Its IRQ domain is provided to gpiolib through `gpio_regmap_config.irq_domain`.

## Risks
The board is input-only, so register mask translation must avoid exposing unsupported output semantics. Precious interrupt status handling matters because reads may acknowledge or alter interrupt state. Incorrect `base` or `irq` parameters can prevent probing or cause shared IRQ conflicts.

## Test/Build Signals
Build coverage comes from enabling `CONFIG_GPIO_104_IDI_48`. Runtime signals are successful port reservation, regmap initialization, regmap IRQ registration, and visibility of 48 GPIO input names with usable IRQ mappings.
