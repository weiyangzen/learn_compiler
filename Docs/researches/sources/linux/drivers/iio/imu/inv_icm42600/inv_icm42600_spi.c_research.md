# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_spi.c

## Purpose
This file is the SPI transport module for ICM-426xx devices. It binds SPI IDs and OF compatibles, creates a SPI-specific regmap, configures interface registers for SPI operation, and hands the device to the shared core probe.

## Important APIs/data structures
- `inv_icm42600_probe()` is the SPI probe entry point.
- `inv_icm42600_spi_bus_setup()` programs I3C disable/enable controls, drive slew rates, and disables I2C.
- `inv_icm42600_id[]` and `inv_icm42600_of_matches[]` enumerate supported chip variants.
- `inv_icm42600_driver` registers the `spi_driver`.

## Control flow
Probe gets chip match data from SPI/OF matching, initializes `devm_regmap_init_spi()` with `inv_icm42600_spi_regmap_config`, and calls `inv_icm42600_core_probe()`. The bus setup callback writes interface configuration, clears I3C-only mode, sets SPI and I2C drive strengths, and disables I2C in `INTF_CONFIG0` before the common core proceeds with device validation and IIO registration.

## Dependencies
It depends on Linux SPI, module device tables, firmware properties, regmap SPI, and shared `inv_icm42600.h` definitions for chip IDs, register fields, PM ops, SPI regmap config, and core probing.

## Integration points
The common ICM42600 core performs reset/setup, interrupt registration, gyro/accel/temp IIO device registration, and buffer handling. This module supplies only the SPI regmap and the bus-specific register configuration needed before shared core use.

## Risks
SPI has no ACK-style discovery, so wrong match data or bad bus wiring may surface later through core WHOAMI checks. Interface register sequencing matters because disabling the wrong serial interface can make the device unreachable. Drive-strength values differ from I2C and should stay aligned with datasheet expectations.

## Test/build signals
Build coverage is the `inv-icm42600-spi` module and `REGMAP_SPI` selection. Runtime signals include successful probe for supported SPI IDs/compatibles, core WHOAMI validation, IIO device registration, and reliable register reads after I2C has been disabled.
