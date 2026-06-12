# Research: sources/linux/drivers/iio/accel/adxl313_spi.c

## Purpose
`adxl313_spi.c` is the SPI transport frontend for the ADXL312/ADXL313/ADXL314 shared IIO core. It configures SPI regmap access, applies SPI-specific setup such as mode selection and disabling I2C mode, and delegates IIO behavior to `adxl313_core_probe()`.

## Important APIs/Data Structures
- `adxl31x_spi_regmap_config[]` mirrors the per-variant access tables used by I2C, but adds `read_flag_mask = BIT(7) | BIT(6)` for multi-byte SPI reads.
- `adxl313_spi_setup()` writes `ADXL313_SPI_3WIRE` when the SPI device is in 3-wire mode and sets `ADXL313_I2C_DISABLE` in `POWER_CTL`.
- `adxl313_spi_probe()` forces `SPI_MODE_3`, calls `spi_setup()`, retrieves chip match data, initializes SPI regmap, and calls the core probe with the SPI setup callback.
- SPI and OF match tables cover ADXL312, ADXL313, and ADXL314.

## Control Flow
When an SPI device binds, probe sets mode 3 and applies it to the controller. It then retrieves matched chip metadata, creates a managed SPI regmap using the variant-indexed config, and calls `adxl313_core_probe()`. During core setup, the SPI setup callback runs before standard identity/range/measurement initialization, ensuring the bus mode and I2C-disable bit are configured early.

## Dependencies
- SPI device model, `spi_setup()`, SPI ID and OF matching.
- Regmap SPI support selected by `CONFIG_ADXL313_SPI`.
- Shared ADXL313 core exports under namespace `IIO_ADXL313`.
- Firmware IRQ names handled by the core if interrupt-backed buffering/events are used.

## Integration Points
- Built as `adxl313_spi.o` when `CONFIG_ADXL313_SPI` is enabled.
- Imports `IIO_ADXL313` and calls `adxl313_core_probe()`.
- Provides SPI-specific register-access semantics while keeping IIO channel/event/FIFO handling in the core.

## Risks
- Forcing `SPI_MODE_3` may conflict with incorrectly described board data; failures surface through `spi_setup()`.
- The 3-wire setup writes `DATA_FORMAT`; future changes must preserve range/full-resolution bits later managed by the core.
- Disabling I2C mode is required for SPI operation and must happen before normal measurement use.
- Match data is assumed present; missing match entries can cause bad chip-info selection.

## Test/Build Signals
- Requires `CONFIG_SPI`, `CONFIG_REGMAP_SPI`, and `CONFIG_ADXL313_SPI`.
- Build should produce `adxl313_spi` and link against `adxl313_core`.
- Probe checks should include 4-wire and 3-wire SPI, all three chip IDs/compatibles, regmap multi-byte reads, and core FIFO/event operation with IRQ wiring.
