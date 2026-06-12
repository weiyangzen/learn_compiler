# Research: sources/linux/drivers/iio/accel/adxl345_spi.c

## Purpose
`adxl345_spi.c` is the SPI transport frontend for the shared ADXL345/ADXL375 IIO core. It configures SPI regmap reads, validates SPI clock limits, handles optional 3-wire setup, determines whether FIFO-read delay is needed, and delegates IIO behavior to the common core.

## Important APIs/Data Structures
- `ADXL345_MAX_SPI_FREQ_HZ` limits SPI operation to 5 MHz.
- `ADXL345_MAX_FREQ_NO_FIFO_DELAY` marks the threshold above which FIFO reads need an extra delay.
- `adxl345_spi_regmap_config` uses 8-bit registers/values, `read_flag_mask = BIT(7) | BIT(6)` for multi-byte reads, the shared volatile-register helper, and MAPLE cache.
- `adxl345_spi_setup()` writes the SPI 3-wire bit in `DATA_FORMAT`.
- `adxl345_spi_probe()` validates max speed, initializes regmap, computes FIFO delay mode, and calls `adxl345_core_probe()` with or without setup callback.
- SPI, OF, and ACPI match tables provide ADXL345/ADXL375 chip metadata.

## Control Flow
Probe rejects controllers configured above 5 MHz. It then initializes a managed SPI regmap and computes `needs_delay` from `spi->max_speed_hz`. If the SPI device is configured for 3-wire mode, probe passes `adxl345_spi_setup()` to the core so the core can set the 3-wire bit before normal data-format finalization. Otherwise it calls the core without setup. The shared core completes identity checks, IIO registration, event setup, and FIFO/IRQ handling.

## Dependencies
- SPI device model and SPI ID/OF/ACPI matching.
- Regmap SPI support.
- Shared ADXL345 core namespace `IIO_ADXL345`.
- Correct SPI controller speed and mode description.

## Integration Points
- Built as `adxl345_spi.o` when `CONFIG_ADXL345_SPI` is enabled.
- Imports shared core exports and provides bus-specific setup for SPI register protocol.
- Supplies FIFO delay policy consumed by the core FIFO transfer path.

## Risks
- The 5 MHz guard is a hard probe failure; incorrectly high board data prevents device registration.
- FIFO delay depends on configured max speed, not measured transfer timing.
- 3-wire setup writes the data-format register and must remain compatible with the core’s later full-resolution configuration.
- ACPI match data maps `ADS0345` to ADXL345 scale metadata.

## Test/Build Signals
- Requires `CONFIG_SPI`, `CONFIG_REGMAP_SPI`, and `CONFIG_ADXL345_SPI`.
- Build should produce `adxl345_spi` and `adxl345_core`.
- Probe tests should include speed below/above 5 MHz, speed above/below the FIFO delay threshold, 3-wire versus 4-wire mode, and ADXL345/ADXL375 match data.
