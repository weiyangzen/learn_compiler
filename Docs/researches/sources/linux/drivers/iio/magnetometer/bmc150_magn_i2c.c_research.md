# Research: sources/linux/drivers/iio/magnetometer/bmc150_magn_i2c.c

## Purpose
This file is the I2C transport wrapper for the shared Bosch BMC150/BMC156/BMM150 magnetometer core. It initializes an I2C regmap and delegates all sensor behavior to `bmc150_magn.c`.

## Important APIs/Data Structures
The main functions are `bmc150_magn_i2c_probe()` and `bmc150_magn_i2c_remove()`. Probe uses `devm_regmap_init_i2c()` with `bmc150_magn_regmap_config`, extracts the I2C ID name when available, and calls `bmc150_magn_probe()`. The file defines I2C IDs for `bmc150_magn`, `bmc156_magn`, and `bmm150_magn`, plus OF compatibles including `bosch,bmm150`.

## Control Flow
The I2C driver probe path creates the regmap, reports regmap initialization failures, and hands the device, regmap, IRQ, and name to the shared core. Remove calls the shared core remove function.

## Dependencies
It depends on I2C, regmap-I2C, the shared BMC150 header/core, OF matching, and the core module namespace `IIO_BMC150_MAGN`. Its PM pointer is `bmc150_magn_pm_ops` from the core.

## Integration Points
This wrapper is built by `CONFIG_BMC150_MAGN_I2C`, which selects `BMC150_MAGN` and `REGMAP_I2C`. It registers an `i2c_driver` named `bmc150_magn_i2c` and maps firmware/I2C enumeration to the core IIO device.

## Risks
If the I2C ID is absent, `name` can remain `NULL`; the core assigns that to `indio_dev->name`, so OF-only enumeration should be checked. The wrapper has no local chip validation, so all correctness depends on the core probe.

## Test/Build Signals
Build with `CONFIG_BMC150_MAGN_I2C=m` and confirm it links against `bmc150_magn.o`. Runtime tests should probe via I2C ID and OF compatible, verify IRQ forwarding, and ensure PM callbacks resolve from the core.
