# Research: sources/linux/drivers/gpio/gpio-da9055.c

## Purpose
Dialog DA9055 PMIC GPIO driver exposing three GPIOs with PMIC register-backed value, direction, and IRQ mapping.

## Important APIs and Data Structures
`struct da9055_gpio` stores the parent DA9055 pointer and gpiochip. `reference_gp` is the callback template. Register encoding uses two-bit port fields shifted by `DA9055_PORT_SHIFT(offset)` and a shared GPIO mode register for output values.

## Control Flow
Probe obtains the parent DA9055 object, copies the gpiochip template, applies optional platform-data base, and registers the chip. Get reads the per-port direction register, then either status register `DA9055_REG_STATUS_B` for inputs or `DA9055_REG_GPIO_MODE0_2` for outputs. Direction-output programs push-pull/VDD_IO mode and then sets the output bit. Direction-input programs active-low GPI mode. `to_irq` maps through `regmap_irq_get_virq()`.

## Dependencies
Depends on DA9055 MFD core, DA9055 register helpers, regmap IRQ data, platform data, and GPIO core.

## Integration Points
Platform name and alias are `da9055-gpio`. The driver registers at `subsys_initcall`, earlier than ordinary module platform registration.

## Risks
Only three GPIOs are exposed. `da9055_gpio_get()` has no explicit default error for unexpected direction values after the switch; if unsupported modes are present, behavior depends on the last register read. Operations can sleep and the template marks `can_sleep = true`.

## Test and Build Signals
Build requires DA9055 MFD support. Runtime validation should cover all three offsets, input/output transitions, output value readback, platform-data base override, and IRQ mapping from `DA9055_IRQ_GPI0`.
