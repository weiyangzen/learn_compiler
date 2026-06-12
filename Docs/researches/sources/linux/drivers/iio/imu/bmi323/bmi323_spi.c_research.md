# Research: sources/linux/drivers/iio/imu/bmi323/bmi323_spi.c

## Purpose
This file provides the SPI transport wrapper for the Bosch BMI323 IMU. It configures a SPI-aware regmap and delegates device setup and IIO behavior to the shared BMI323 core.

## Important APIs/Data Structures
- `bmi323_regmap_spi_read()` performs a regmap read with `spi_write_then_read()`.
- `bmi323_regmap_spi_write()` adapts regmap's padded write buffer by moving the register byte and writing from the adjusted offset.
- `bmi323_regmap_bus` supplies custom read/write callbacks.
- `bmi323_spi_regmap_config` uses 8-bit registers, 16-bit little-endian values, one pad byte for reads, SPI read flag bit 7, and `BMI323_CFG_RES_REG` as the maximum register.
- `bmi323_spi_probe()` initializes regmap and calls `bmi323_core_probe()`.

## Control Flow
SPI probe creates a regmap over the SPI device and hands off to the common core. Read transactions rely on regmap's `pad_bits` and `read_flag_mask` to produce the BMI323 read frame with one dummy byte. Write transactions remove the regmap padding arrangement before calling `spi_write()`.

## Dependencies
- Depends on Linux SPI core, regmap, device ID helpers, module support, and `bmi323.h`.
- Imports `IIO_BMI323` for `bmi323_core_probe()` and `bmi323_core_pm_ops`.

## Integration Points
- Matches SPI modalias `"bmi323"` and device-tree compatible `"bosch,bmi323"`.
- Shares all runtime behavior, PM handling, trigger, FIFO, and event support with the common BMI323 core.

## Risks
- The write callback mutates the regmap-provided data buffer before transmitting; it depends on regmap's SPI buffer layout with the configured padding.
- Incorrect `pad_bits` or read flag settings would shift 16-bit register values or expose dummy bytes to the core.
- SPI mode and board-level chip-select timing are not configured here and must be correct in the SPI controller/device description.

## Test/Build Signals
- Build with the BMI323 SPI module enabled and check `MODULE_IMPORT_NS("IIO_BMI323")`.
- Runtime signals include successful SPI regmap initialization, correct chip-ID/config reads through padded read cycles, and normal IIO registration from the core.
