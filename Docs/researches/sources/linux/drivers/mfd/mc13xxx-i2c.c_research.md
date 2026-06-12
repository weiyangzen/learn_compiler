# Research: sources/linux/drivers/mfd/mc13xxx-i2c.c

## Purpose
This file is the I2C transport driver for MC13892 and MC34708 PMIC variants. It creates an 8-bit register, 24-bit value regmap over I2C and delegates all shared initialization to the MC13xxx common core.

## Important APIs and Data Structures
`mc13xxx_i2c_device_id[]` and `mc13xxx_dt_ids[]` map I2C/OF identifiers to `struct mc13xxx_variant` pointers. `mc13xxx_regmap_i2c_config` defines `reg_bits = 8`, `val_bits = 24`, `max_register = MC13XXX_NUMREGS`, and no cache. Driver entry points are `mc13xxx_i2c_probe()` and `mc13xxx_i2c_remove()`.

## Control Flow
Probe allocates `struct mc13xxx`, stores it as device driver data, copies `client->irq`, initializes an I2C regmap with `devm_regmap_init_i2c()`, resolves the matched variant with `i2c_get_match_data()`, and calls `mc13xxx_common_init()`. Remove calls `mc13xxx_common_exit()`. The driver registers at `subsys_initcall()` and unregisters at module exit.

## Dependencies
The file depends on I2C, OF match data, regmap, the private `mc13xxx.h`, and the common functions in `mc13xxx-core.c`.

## Integration Points
It integrates MC13xxx devices into the common core using only a bus-specific regmap and variant pointer. Child devices are not registered here; they are added by `mc13xxx_common_init()`.

## Risks
Only MC13892 and MC34708 are listed for I2C, while MC13783 is SPI-only in this subset. If match data is absent, `mc13xxx->variant` can be null before common init uses it. The module author string is missing a closing angle bracket, a cosmetic metadata issue.

## Test and Build Signals
Build with I2C, regmap, and `CONFIG_MFD_MC13XXX_I2C` or equivalent. Runtime signals are regmap initialization success, revision print from the common core, and child device creation.
