# Research: sources/linux/drivers/gpu/drm/sitronix/st7571-spi.c

## Purpose
Provides the SPI transport shim for the shared Sitronix ST7567/ST7571 DRM core.

## Important APIs/data structures
Defines a simple SPI regmap config, `st7571_spi_probe()`, `st7571_spi_remove()`, OF and SPI ID tables, and the `st7571_spi_driver`.

## Control flow
Probe initializes a SPI regmap with 8-bit register/value fields and multi-write support, calls shared `st7571_probe()`, and stores the returned device. Remove calls `st7571_remove()`.

## Dependencies
Depends on SPI, regmap SPI support, module infrastructure, and the exported ST7571 core symbols from `st7571.c`.

## Integration points
This transport is selected by `CONFIG_DRM_ST7571_SPI` and matches the same DT compatibles as the I2C transport. The shared core receives the regmap and panel data through `device_get_match_data()`.

## Risks
Any command/data encoding assumptions are delegated to the core regmap writes. Probe error messages currently say "Failed to initialize regmap" even when `st7571_probe()` fails after regmap creation.

## Test/build signals
Builds as `st7571-spi`. Runtime validation is successful SPI probe, DRM device registration by the core, and visible panel updates.
