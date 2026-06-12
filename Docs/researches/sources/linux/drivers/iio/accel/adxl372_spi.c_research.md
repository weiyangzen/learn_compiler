# Research: sources/linux/drivers/iio/accel/adxl372_spi.c

## Purpose
This is the SPI transport wrapper for ADXL371/ADXL372. It configures SPI regmap framing and delegates all sensor behavior to the shared ADXL372 core.

## Important APIs/data structures
`adxl372_spi_regmap_config` uses 7 register bits, 1 pad bit, 8 value bits, `BIT(0)` as the read flag, and `adxl372_readable_noinc_reg()` for FIFO support. SPI and OF match tables carry chip-info pointers.

## Control flow
Probe retrieves chip-info match data, creates an SPI regmap with the ADXL372 framing, and calls `adxl372_probe()` with `spi->irq`. Module registration is handled by `module_spi_driver()`.

## Dependencies
The file depends on SPI, regmap, module/device matching, and `adxl372.h`. It imports namespace `IIO_ADXL372`.

## Integration points
The wrapper matches `"adxl371"` and `"adxl372"` on SPI and OF compatibles. The shared core uses the regmap for all register and FIFO operations; no extra transport callback is needed.

## Risks
The SPI regmap bit layout must match the device protocol; a wrong read flag or pad-bit setting breaks every core access. Missing or mismatched chip-info data affects FIFO exposure and timing conversions.

## Test/build signals
Build signals include SPI driver registration and namespace import. Runtime signals are successful regmap initialization, core ID verification, direct reads, event operation, and FIFO buffering on ADXL372-capable devices.
