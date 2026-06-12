# Research: sources/linux/drivers/gpio/gpio-ds4520.c

## Purpose
I2C gpio-regmap driver for the Analog Devices DS4520 I/O expander.

## Important APIs and Data Structures
The driver uses a simple 8-bit `regmap_config` and `gpio_regmap_config`. It defines register offsets for pull-up, I/O control, and I/O status, then adds a DT-provided base offset from the `reg` property.

## Control Flow
Probe reads the device `reg` property as a base, initializes an I2C regmap, fills gpio-regmap addresses for data, set, and direction-output registers, and registers the GPIO provider through `devm_gpio_regmap_register()`.

## Dependencies
Depends on I2C, regmap, gpio-regmap, firmware properties, and the device tree compatible.

## Integration Points
OF compatible is `adi,ds4520-gpio`; I2C ID is `ds4520-gpio`. The gpio-regmap helper supplies the actual gpiochip callbacks.

## Risks
The driver requires the `reg` property and treats it as an address offset for all GPIO registers. There is no custom validation of line count or device identity in this file. Behavior depends on gpio-regmap semantics for direction-output and set registers.

## Test and Build Signals
Build requires `CONFIG_GPIO_REGMAP`, I2C, and regmap. Runtime checks should verify `reg` property parsing, regmap initialization, gpio-regmap registration, and expected register offsets for status, pull-up/set, and control.
