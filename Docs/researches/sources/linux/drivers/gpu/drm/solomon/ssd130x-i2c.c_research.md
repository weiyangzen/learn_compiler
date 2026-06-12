# Research: sources/linux/drivers/gpu/drm/solomon/ssd130x-i2c.c

## Purpose
Provides the I2C bus driver for the shared SSD130x DRM core.

## Important APIs/data structures
Defines an 8-bit regmap config, `ssd130x_i2c_probe()`, remove/shutdown callbacks, and an OF table for SH1106, SSD1305/6/7/9, deprecated `ssd130xfb-i2c` compatibles, and SSD1322/25/27.

## Control flow
Probe creates an I2C regmap, calls shared `ssd130x_probe()`, and stores driver data. Remove and shutdown delegate to core cleanup/power-down helpers.

## Dependencies
Depends on Linux I2C, module support, regmap I2C selected by Kconfig, and exported core symbols from `ssd130x.c`.

## Integration points
Match-table `.data` entries point into `ssd130x_variants`, letting the core select family-specific mode, init, and update behavior.

## Risks
The I2C path has no custom read/write wrapper, so it relies on the standard regmap encoding of SSD13XX command/data control bytes. Unsupported controllers on I2C will not match unless listed here.

## Test/build signals
Builds under `CONFIG_DRM_SSD130X_I2C`. Runtime success requires matching OF data, successful regmap init, DRM registration, and functional display updates.
