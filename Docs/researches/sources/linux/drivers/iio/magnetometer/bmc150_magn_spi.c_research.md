# Research: sources/linux/drivers/iio/magnetometer/bmc150_magn_spi.c

## Purpose
This file is the SPI transport wrapper for the shared Bosch BMC150/BMC156/BMM150 magnetometer core. It creates an SPI regmap and delegates all IIO, compensation, buffer, and PM behavior to `bmc150_magn.c`.

## Important APIs/Data Structures
`bmc150_magn_spi_probe()` initializes regmap with `devm_regmap_init_spi()` and calls `bmc150_magn_probe()` with the SPI device, IRQ, and SPI ID name. `bmc150_magn_spi_remove()` calls `bmc150_magn_remove()`. The SPI ID table covers `bmc150_magn`, `bmc156_magn`, and `bmm150_magn`.

## Control Flow
Probe obtains the `spi_device_id`, initializes regmap using the core's exported regmap configuration, and exits through the shared probe. Remove delegates teardown to the shared core. The wrapper does not alter SPI mode or speed locally.

## Dependencies
It depends on SPI, regmap-SPI, the BMC150 shared header/core, module namespace `IIO_BMC150_MAGN`, and Kconfig selection of `BMC150_MAGN`.

## Integration Points
The wrapper registers an `spi_driver` named `bmc150_magn_spi`. It is built by `CONFIG_BMC150_MAGN_SPI`, which selects the shared core and `REGMAP_SPI`.

## Risks
There is no OF match table in this wrapper, so SPI firmware enumeration must rely on modalias/ID registration unless handled elsewhere. SPI bus configuration is left at board/controller defaults; incompatible mode settings would surface as regmap transfer failures or invalid chip ID in the core.

## Test/Build Signals
Build with `CONFIG_BMC150_MAGN_SPI=m` and verify the namespace import and core object link. Runtime validation should check SPI modalias probing, regmap communication, chip ID validation in the core, IRQ forwarding, and removal cleanup.
