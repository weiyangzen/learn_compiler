# Research: sources/linux/drivers/iio/pressure/zpa2326_spi.c

## Purpose
This file implements the SPI regmap transport for the Murata ZPA2326 pressure sensor and hands common behavior to the shared core.

## Important APIs/Data Structures
`zpa2326_regmap_spi_config` uses 8-bit registers/values, core access predicates, max register, and read flag bits for read plus auto-increment. Probe enforces `SPI_MODE_3` and caps speed at 1 MHz.

## Control Flow
Probe creates a SPI regmap, configures the SPI device mode/speed, calls `spi_setup()`, then delegates to `zpa2326_probe()` with base `ZPA2326_DEVICE_ID` and the SPI IRQ. Remove calls `zpa2326_remove()`.

## Dependencies
The wrapper depends on SPI, regmap, module/device tables, and `zpa2326.h`. PM hooks are supplied via `ZPA2326_PM_OPS`.

## Integration Points
It matches SPI id `zpa2326` and OF compatible `murata,zpa2326`, and imports `IIO_ZPA2326`. The shared core handles IIO channels, PM, interrupts, and buffering after regmap setup.

## Risks
The wrapper overrides board-provided SPI mode and max speed, which protects protocol correctness but can surprise board debugging. Read flag mask includes auto-increment, so bulk reads rely on regmap framing matching the sensor's SPI protocol.

## Test/Build Signals
Build with SPI, regmap, and ZPA2326 core enabled. Runtime tests should verify SPI setup, chip id validation, raw reads, IRQ/polling behavior, triggered buffers, and PM callbacks.

