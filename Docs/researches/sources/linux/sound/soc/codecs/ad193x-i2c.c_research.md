# Research: sources/linux/sound/soc/codecs/ad193x-i2c.c

## Purpose
This file is the I2C transport wrapper for AD1936 and AD1937 codecs. It creates an I2C regmap with the address/value geometry required by these devices and delegates common codec registration to `ad193x_probe()`.

## Important APIs/data structures
The important data is `ad193x_id[]`, mapping `ad1936` and `ad1937` to `AD193X`, and `ad193x_i2c_driver`. `ad193x_i2c_probe()` copies `ad193x_regmap_config`, sets `val_bits = 8` and `reg_bits = 8`, creates a managed I2C regmap, and calls `ad193x_probe()`.

## Control flow
The module registers an I2C driver named `ad193x`. On probe, it constructs the transport-specific regmap config and passes the resulting regmap plus match data to the common AD193x codec core. The common core then allocates state, initializes the component, and registers the DAI.

## Dependencies
Dependencies are Linux I2C, regmap I2C support, ASoC headers, and the shared declarations in `ad193x.h`. The file depends on `ad193x.c` exporting `ad193x_regmap_config` and `ad193x_probe()`.

## Integration points
The wrapper integrates with I2C device IDs `ad1936` and `ad1937`. It provides the bus-specific module table for autoloading and leaves all audio behavior to the common AD193x implementation.

## Risks
The probe passes `(uintptr_t)i2c_get_match_data(client)` as the type. For pure `i2c_device_id` matching without OF/ACPI match data, this can depend on how the I2C core supplies match data in the kernel version represented by this source. If match data is absent, the type becomes zero, which is currently `AD193X`, but that coupling is implicit. Wrong regmap bit widths would make all register I/O fail.

## Test/build signals
Build with I2C, regmap, and the shared AD193x core. Runtime signals are I2C probe for `ad1936`/`ad1937`, successful regmap accesses with 8-bit registers and values, and common-core DAI/control registration. Probe should be tested through both board-file/I2C-ID and firmware-node matching if supported.
