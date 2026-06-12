# Research: sources/linux/drivers/tty/serial/sc16is7xx_spi.c

## Purpose
`sc16is7xx_spi.c` is the SPI transport wrapper for the SC16IS7xx common UART driver. It configures SPI bus parameters, creates per-channel SPI regmaps, and delegates device operation to the common core.

## Important APIs/Data Structures
- `SC16IS7XX_SPI_READ_BIT` marks SPI reads in the regmap address phase.
- `sc16is7xx_spi_probe()` validates/configures SPI mode, builds channel regmaps, and calls the common probe.
- `sc16is7xx_spi_remove()` calls common removal.
- `sc16is7xx_spi_id_table` maps SPI modalias names to devtypes.
- `struct spi_driver sc16is7xx_spi_driver` binds SPI IDs, shared OF matches, and probe/remove callbacks.

## Control Flow
- Probe forces 8-bit words, rejects non-mode-0 configurations, supplies a default mode and 4 MHz default max speed, then calls `spi_setup()`.
- Match data is retrieved with `spi_get_device_match_data()`.
- The shared regmap config is copied and customized per UART channel. SPI read masks include both the channel mask and `SC16IS7XX_SPI_READ_BIT`; write masks use only the channel mask.
- Common `sc16is7xx_probe()` receives the prepared regmaps and `spi->irq`.

## Dependencies
- Depends on Linux SPI, regmap, module, units, device matching, and `sc16is7xx.h`.
- Imports the common namespace `SERIAL_NXP_SC16IS7XX`.

## Integration Points
- Shares variant tables and OF match data with the I2C transport.
- The comment about regmap default read flag behavior documents why the read bit must be explicitly ORed when using custom masks.
- IRQ-less SPI devices use the common polling fallback.

## Risks
- SPI mode validation only permits mode 0; board descriptions with incompatible mode bits fail probe.
- Defaulting speed to 4 MHz may be conservative or unexpected if firmware omits `spi-max-frequency`.
- Missing the explicit read bit would silently break register reads because custom regmap masks suppress the default.

## Test/Build Signals
- Build as the SPI interface module and verify imports from the common SC16IS7xx namespace.
- Runtime checks include `spi_setup()` success, regmap initialization for all active channels, common probe LSR read, and `ttySC*` creation.
