# Research: sources/linux/drivers/iio/accel/kxsd9-i2c.c

## Purpose

This file is the I2C transport interface for the Kionix KXSD9 accelerometer common driver. It creates a simple I2C regmap and delegates probe, remove, and PM behavior to the shared KXSD9 code.

## Important APIs/Data Structures

`kxsd9_i2c_probe()` defines an 8-bit register/8-bit value regmap with max register `0x0e`, initializes it through `devm_regmap_init_i2c()`, and calls `kxsd9_common_probe()`. `kxsd9_i2c_remove()` calls `kxsd9_common_remove()`. OF and I2C ID tables bind `kionix,kxsd9` and `kxsd9`.

## Control Flow

Probe creates the regmap, reports initialization errors with `%pe`, then calls the common probe with device, regmap, and I2C name. Remove delegates to common cleanup. PM ops are provided by `kxsd9_dev_pm_ops` from the common implementation.

## Dependencies

The wrapper depends on Linux I2C, regmap, module matching, and `kxsd9.h` declarations from the shared KXSD9 implementation outside this file set. It imports namespace `IIO_KXSD9`.

## Integration Points

It registers as `kxsd9` and provides transport access only. IIO channels, raw reads, configuration, and PM details are owned by the common KXSD9 code.

## Risks

Because the common implementation is outside the requested source set, this file's behavior depends on `kxsd9_common_probe()` accepting the local regmap constraints. The max register is hard-coded; if the common driver needs registers beyond `0x0e`, I2C access would fail. Remove must remain aligned with common probe resource ownership.

## Test/Build Signals

Build with the KXSD9 common driver and I2C/regmap support. Runtime checks include regmap initialization, common probe success, raw IIO reads through the common layer, PM callbacks via `kxsd9_dev_pm_ops`, and common remove cleanup.
