# Research: sources/linux/include/linux/mfd/da9055/core.h

## Purpose
This header declares the core DA9055 PMIC MFD state, key IRQ numbers, regmap I/O helpers, lifecycle APIs, and exported regmap configuration.

## Important APIs/data structures
- IRQ constants name alarm, tick, non-key, regulator, and HWMON interrupt IDs.
- `struct da9055` stores regmap, regmap IRQ data, device, I2C client, IRQ base, and chip IRQ.
- Inline helpers wrap single register read/write, bulk read, raw group write, and bit update through regmap.
- `da9055_device_init()` and `da9055_device_exit()` manage core setup/teardown.
- `da9055_regmap_config` is exported for bus glue.

## Control flow
I2C probe creates `struct da9055`, configures the regmap, and calls `da9055_device_init()`. Child drivers use the inline helpers for register access. Removal calls `da9055_device_exit()`.

## Dependencies
The header includes interrupt and regmap headers and references `struct device` and `struct i2c_client`. It depends on I2C, regmap/regmap-irq, IRQ framework, and DA9055 MFD child drivers.

## Integration points
Regulator, RTC, HWMON, onkey, and other DA9055 child drivers consume the shared struct, IRQ IDs, and register helpers. Bus glue uses the exported regmap config.

## Risks
`da9055_reg_read()` returns either a register value or negative error, so callers must test for negative values before treating the result as data. `da9055_group_write()` uses `regmap_raw_write()` while group read uses `regmap_bulk_read()`; regmap formatting must match the chip's expectations. Header include order must provide `struct i2c_client` when needed.

## Test/build signals
Compile DA9055 I2C/core and children. Runtime validation should cover init/exit, single and bulk register I/O, IRQ chip setup for the named interrupt groups, and child device registration.
