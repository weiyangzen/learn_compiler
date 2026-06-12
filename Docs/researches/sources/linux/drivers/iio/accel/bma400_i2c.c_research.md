# Research: sources/linux/drivers/iio/accel/bma400_i2c.c

## Purpose
This is the I2C transport wrapper for Bosch BMA400. It creates the I2C regmap and delegates shared IIO setup to the BMA400 core.

## Important APIs/data structures
`bma400_i2c_probe()` uses `bma400_regmap_config` and `bma400_probe()`. I2C and OF match tables provide the `"bma400"` name and `"bosch,bma400"` compatible.

## Control flow
Probe retrieves the I2C device ID, initializes a devm I2C regmap, reports regmap creation errors, and calls `bma400_probe()` with the client device, regmap, IRQ, and ID name. Driver registration uses `module_i2c_driver()`.

## Dependencies
The file depends on Linux I2C, regmap, module/device tables, and `bma400.h`. It imports namespace `IIO_BMA400`.

## Integration points
The wrapper supplies the core with transport access and the IRQ number. All channel, event, regulator, and buffer behavior is implemented in `bma400_core.c`.

## Risks
The wrapper depends on an I2C device ID being available to provide the name passed to the core. Any mismatch between I2C regmap behavior and the shared register constants will surface as core probe or runtime register failures.

## Test/build signals
Build signals include I2C driver registration and namespace import. Runtime signals are I2C regmap creation, chip ID validation in the core, IIO device registration, and working IRQ/buffer paths when `client->irq` is present.
