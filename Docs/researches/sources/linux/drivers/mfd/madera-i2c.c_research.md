# Research: sources/linux/drivers/mfd/madera-i2c.c

## Purpose
`madera-i2c.c` is the I2C transport frontend for Cirrus Logic Madera codecs. It selects the correct I2C regmap configurations for the matched codec type and delegates shared initialization to `madera_dev_init()`.

## Important APIs/Data Structures
The probe selects `cs47l15`, `cs47l35`, `cs47l85`, `cs47l90`, or `cs47l92` 16-bit and 32-bit I2C regmap configs based on match data. `madera_i2c_id` maps I2C names to `enum madera_type` values. The driver references `madera_pm_ops` and `madera_of_match` from the core.

## Control Flow
Probe gets match data, validates that support for the codec family is compiled in, allocates `struct madera`, creates both I2C regmaps, fills type/name/device/IRQ fields, and calls `madera_dev_init()`. Remove retrieves the shared state and calls `madera_dev_exit()`.

## Dependencies
The file depends on I2C, regmap, OF matching, `<linux/mfd/madera/core.h>`, and the internal declarations in `madera.h`.

## Integration Points
This frontend is the entry point for I2C-connected Madera devices. The shared core owns power/reset/child registration after the bus-specific regmaps are prepared.

## Risks
If the matched codec family is disabled in Kconfig, probe returns `-EINVAL` after logging the missing support. A missing or wrong match data value prevents regmap selection.

## Test/Build Signals
Build should cover all enabled Madera I2C regmap symbols. Runtime validation is successful creation of both regmaps, correct type name reporting, IRQ propagation to the core, and clean remove through `madera_dev_exit()`.
