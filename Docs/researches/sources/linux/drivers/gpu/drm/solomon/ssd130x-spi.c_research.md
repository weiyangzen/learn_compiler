# Research: sources/linux/drivers/gpu/drm/solomon/ssd130x-spi.c

## Purpose
Provides the SPI bus driver for the shared SSD130x DRM core.

## Important APIs/data structures
Defines `ssd130x_spi_transport`, custom regmap write/read callbacks, `ssd130x_spi_probe()`, remove/shutdown callbacks, OF match data, and SPI IDs.

## Control flow
Probe gets the `dc` GPIO, allocates transport state, initializes a custom write-only regmap, calls `ssd130x_probe()`, and stores the device. The write callback interprets the first byte as SSD13XX command/data selector, drives D/C#, strips that byte, and writes the payload over SPI.

## Dependencies
Depends on SPI, GPIO descriptors, regmap, module support, and `ssd130x.h`.

## Integration points
Imports the `DRM_SSD130X` namespace and uses `ssd130x_variants` match data. It extends bus coverage to SSD1331 in addition to SSD130x/132x families.

## Risks
The read callback is unsupported, so command paths must not require register reads. SPI ID `driver_data` is an enum index, while OF match data points at variant structures; probe relies on `device_get_match_data()`.

## Test/build signals
Builds under `CONFIG_DRM_SSD130X_SPI`. Runtime signals are successful `dc` GPIO acquisition, core probe, DRM registration, and packet transmission with correct D/C# state.
