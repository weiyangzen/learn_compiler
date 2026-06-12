# Research: sources/linux/drivers/gpio/gpio-tn48m.c

## Purpose
This driver exposes small GPIO blocks in the Delta TN48M CPLD using the `gpio-regmap` helper. It supports separate compatible strings for four-line output and four-line input blocks.

## Important APIs/Data Structures
`enum tn48m_gpio_type` distinguishes `TN48M_GP0` output blocks from `TN48M_GPI` input blocks. `struct tn48m_gpio_config` describes line count, lines per register, and block type. Probe fills `struct gpio_regmap_config`.

## Control Flow
`tn48m_gpio_probe()` requires a parent device, match data, a `reg` property for the CPLD register base, and a parent regmap. It sets `reg_set_base` for output blocks or `reg_dat_base` for input blocks and registers the GPIO regmap provider.

## Dependencies
The driver depends on a parent regmap, OF match data, platform devices, and `CONFIG_GPIO_REGMAP`.

## Integration Points
It binds to `delta,tn48m-gpo` and `delta,tn48m-gpi`, usually as child devices of a CPLD MFD/regmap provider.

## Risks
The output enum is named `TN48M_GP0` with a zero character, which can be confused with `GPO` in maintenance. No direction or get/set callbacks are local; correctness depends entirely on `gpio-regmap` configuration and the parent regmap's register layout.

## Test/Build Signals
Build requires gpio-regmap and regmap support. Runtime validation should confirm the parent regmap is present, `reg` points to the intended CPLD register, GPO lines are writable, and GPI lines are read-only from gpiolib's perspective.
