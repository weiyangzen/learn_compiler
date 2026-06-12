# Research: sources/linux/drivers/iio/imu/bno055/bno055_i2c.c

## Purpose
This file provides the I2C transport wrapper for the Bosch BNO055 IMU and delegates sensor behavior to the shared BNO055 core.

## Important APIs/Data Structures
- `BNO055_I2C_XFER_BURST_BREAK_THRESHOLD` is set to 3 and controls how the core groups buffered scan register reads on I2C.
- `bno055_i2c_probe()` creates an I2C regmap with `bno055_regmap_config` and calls `bno055_probe()`.
- Device ID tables include I2C ID `"bno055"` and device-tree compatible `"bosch,bno055"`.
- `bno055_driver` is the `i2c_driver` registered by `module_i2c_driver()`.

## Control Flow
Probe initializes the regmap using `devm_regmap_init_i2c()`. On success it calls the common probe with I2C burst threshold 3 and `sw_reset=true`, allowing the shared core to reset through the BNO055 system trigger when no hardware reset GPIO exists.

## Dependencies
- Depends on Linux I2C, regmap-I2C, module/device-table helpers, and `bno055.h`.
- Imports namespace `IIO_BNO055`.

## Integration Points
- Matches device-tree BNO055 nodes and I2C modaliases.
- Supplies the transport-specific burst threshold to the common buffered scan path.

## Risks
- The burst threshold is a performance/consistency tradeoff; too much splitting adds overhead, while too much bursting may read unwanted gaps.
- Software reset is allowed on I2C; boards without reset GPIO rely on the reset register path working reliably.

## Test/Build Signals
- Build with `CONFIG_BOSCH_BNO055_I2C` and confirm namespace import/linkage.
- Runtime signals include successful regmap initialization, common probe success, reset behavior without a reset GPIO, and valid buffered scans over I2C.
