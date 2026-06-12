# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_spi.c

## Purpose

This file implements the SPI transport driver for the ST LSM6DSx IMU core. It maps SPI modalias and OF compatible entries to hardware IDs, creates an 8-bit SPI regmap, and delegates all sensor functionality to the shared core.

## Important APIs/Data Structures

- `st_lsm6dsx_spi_regmap_config` defines 8-bit register and value fields.
- `st_lsm6dsx_spi_probe()` obtains hardware ID from the SPI device ID table, initializes SPI regmap, and calls `st_lsm6dsx_probe()`.
- `st_lsm6dsx_spi_of_match[]` maps many `st,*` compatible strings to `enum st_lsm6dsx_hw_id`.
- `st_lsm6dsx_spi_id_table[]` maps modalias names to the same hardware IDs.

## Control Flow

- SPI core matches the device, probe reads `spi_get_device_id(spi)->driver_data`, and initializes regmap with `devm_regmap_init_spi()`.
- The shared probe receives `&spi->dev`, `spi->irq`, the hardware ID, and the regmap.
- Runtime behavior after probe is entirely in the shared core, FIFO, and sensor-hub files.

## Dependencies

- SPI core and regmap-SPI backend.
- Shared LSM6DSX header and exported namespace.
- PM ops exported by the core through `st_lsm6dsx_pm_ops`.

## Integration Points

- Supports the same broad family of LSM6DSx-compatible names as the I2C wrapper.
- Supplies the SPI IRQ number to the core for data-ready, FIFO, and event processing.
- Uses `pm_sleep_ptr(&st_lsm6dsx_pm_ops)` so suspend/resume behavior is bus-independent.

## Risks

- Probe depends on a non-NULL SPI ID entry; OF-only devices still need modalias resolution that provides an ID.
- Match tables must stay synchronized with the core settings table and header enum.
- No SPI-specific read/write flags are set in this file; behavior depends on regmap-SPI defaults being appropriate for these chips.

## Test/Build Signals

- Build signal: module registration through `module_spi_driver(st_lsm6dsx_driver)`.
- Probe signal: SPI regmap setup should succeed and core WHOAMI validation should pass.
- Match signal: each supported compatible/modalias should resolve to the correct hardware ID.
- Namespace signal: module imports `IIO_LSM6DSX`.
