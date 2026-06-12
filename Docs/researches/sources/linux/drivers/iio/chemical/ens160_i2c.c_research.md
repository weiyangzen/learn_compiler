# Research: sources/linux/drivers/iio/chemical/ens160_i2c.c

## Purpose
This file is the I2C transport wrapper for the ScioSense ENS160 shared IIO core. It creates an 8-bit I2C regmap and delegates initialization and IIO registration to the core.

## Important APIs/data structures
`ens160_regmap_i2c_conf` sets 8-bit register and value fields. `ens160_i2c_probe()` creates the regmap and calls `devm_ens160_core_probe()` with the client IRQ and name `ens160`.

## Control flow
Probe initializes the regmap with `devm_regmap_init_i2c()`, returns a probed error on failure, then invokes the shared core. Module registration uses `module_i2c_driver()`.

## Dependencies
The wrapper depends on I2C, REGMAP_I2C, the ENS160 shared header/core, and sleep PM ops.

## Integration points
It binds to I2C ID `ens160` and OF compatible `sciosense,ens160`, imports `IIO_ENS160`, and attaches `ens160_pm_ops`.

## Risks
The wrapper passes `client->irq` directly, so platforms without IRQ get no hardware data-ready trigger. Address selection depends on the ADDR pin as documented in the file header.

## Test/build signals
Build with `CONFIG_ENS160_I2C`. Runtime checks include regmap creation, compatible and ID binding, IRQ/no-IRQ probe paths, core initialization, and PM callbacks through the I2C device.
