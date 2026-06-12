# Research: sources/linux/drivers/iio/chemical/ens160_spi.c

## Purpose
This file is the SPI transport wrapper for the ScioSense ENS160 shared IIO core. It configures SPI regmap framing and delegates the sensor implementation to the core.

## Important APIs/data structures
`ens160_regmap_spi_conf` uses 8-bit registers/values, `reg_shift = -1`, and `read_flag_mask = BIT(0)` to match ENS160 SPI command encoding. `ens160_spi_probe()` creates the SPI regmap and calls `devm_ens160_core_probe()` with `spi->irq`.

## Control flow
Probe initializes a devm SPI regmap, returns a probed error if that fails, and invokes the core. Module registration uses `module_spi_driver()`.

## Dependencies
The wrapper depends on SPI, REGMAP_SPI, the ENS160 shared header/core, and exported sleep PM ops.

## Integration points
It binds to SPI ID `ens160` and OF compatible `sciosense,ens160`, imports `IIO_ENS160`, and attaches `ens160_pm_ops`.

## Risks
SPI command framing is encoded entirely in the regmap config; an incorrect shift or read flag would break all register access. IRQ is optional and controls whether a data-ready trigger is available.

## Test/build signals
Build with `CONFIG_ENS160_SPI`. Runtime checks include SPI regmap register access, part-ID verification through the core, optional IRQ trigger setup, direct reads, buffered scans, and suspend/resume.
