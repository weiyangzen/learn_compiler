# Research: sources/linux/sound/soc/codecs/pcm512x-i2c.c

## Purpose
This file is the I2C wrapper for PCM512x-family DACs and related TAS575x variants. It customizes the shared regmap for I2C auto-increment, initializes it, and delegates to the shared PCM512x core.

## Important APIs/data structures
- `pcm512x_i2c_probe()` copies `pcm512x_regmap`, sets `read_flag_mask` and `write_flag_mask` to `0x80`, initializes an I2C regmap, and calls `pcm512x_probe()`.
- `pcm512x_i2c_remove()` calls `pcm512x_remove()`.
- `pcm512x_i2c_id[]` covers PCM5121/5122, PCM5141/5142, PCM5242, TAS5754, and TAS5756.
- `pcm512x_of_match[]` and `pcm512x_acpi_match[]` provide OF and ACPI matching.
- `pcm512x_i2c_driver` uses `pm_ptr(&pcm512x_pm_ops)`.

## Control flow
After device match, probe adjusts regmap flags required by I2C address auto-increment, creates the regmap, and hands control to the core. Remove and PM behavior delegate to core exports.

## Dependencies
The file depends on I2C, ACPI/OF match infrastructure, module support, and `pcm512x.h`. The audio driver logic, runtime PM, clocks, regulators, PLL setup, and controls live in `pcm512x.c`.

## Integration points
It integrates with firmware through I2C IDs, OF compatibles, and ACPI IDs. It integrates with the shared core through `pcm512x_probe()`, `pcm512x_remove()`, `pcm512x_pm_ops`, and `pcm512x_regmap`.

## Risks
The I2C regmap flag adjustment is essential; removing it would break sequential register access. Variant support differs slightly from the SPI wrapper because I2C includes TAS5754/TAS5756 and ACPI IDs. PM ops must remain exported by the core.

## Test/build signals
Signals include successful regmap creation with auto-increment flags, core probe success, wrapper remove calling core remove, and runtime PM callbacks resolving during build.
