# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_spi.c

## Purpose
This file is the SPI transport module for ICM-456xx devices. It binds SPI IDs and OF compatibles to chip-info records, creates a SPI regmap, sets SPI drive slew rate, and delegates setup to the shared core.

## Important APIs/data structures
- `inv_icm45600_probe()` is the SPI probe entry point.
- `inv_icm45600_spi_bus_setup()` programs `DRIVE_CONFIG0` SPI slew rate.
- `inv_icm45600_id[]` and `inv_icm45600_of_matches[]` map all supported chip names to chip info.
- `inv_icm45600_driver` registers the `spi_driver`.

## Control flow
Probe obtains chip info through `spi_get_device_match_data()`, initializes `devm_regmap_init_spi()`, and calls `inv_icm45600_core_probe()` with reset enabled plus the SPI bus setup callback. The callback updates only the SPI slew-rate field before/after core reset as requested by the core setup sequence.

## Dependencies
It depends on SPI, regmap SPI, bitfield helpers, module device tables, and `inv_icm45600.h` exports for chip info, PM ops, register masks, and core probe.

## Integration points
The module imports `IIO_ICM45600`. It provides the physical SPI access layer; the core wraps it for 16-bit virtual register access and initializes regulators, interrupts, FIFO, and IIO devices.

## Risks
SPI match data is mandatory and wrong chip info will later produce WHOAMI warnings/errors. The bus setup only configures slew rate, so any future SPI-specific interface bits must be added deliberately. Reset re-runs bus setup, so the callback must remain idempotent.

## Test/build signals
Build signals are successful `inv-icm45600-spi` module compilation. Runtime signals include SPI probe success, correct WHOAMI, stable reads after reset and slew-rate programming, and functional accel/gyro IIO devices.
