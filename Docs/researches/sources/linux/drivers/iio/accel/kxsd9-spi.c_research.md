# Research: sources/linux/drivers/iio/accel/kxsd9-spi.c

## Purpose
This file is the SPI bus wrapper for the Kionix KXSD9 accelerometer. It creates an SPI-backed regmap and delegates all IIO device setup, data handling, buffering, and power management behavior to the shared KXSD9 core in `kxsd9.c`.

## Important APIs/Data Structures
The main entry points are `kxsd9_spi_probe()` and `kxsd9_spi_remove()`. Probe sets `spi->mode = SPI_MODE_0`, initializes an 8-bit register/8-bit value regmap with `devm_regmap_init_spi()`, and calls `kxsd9_common_probe()`. Remove calls `kxsd9_common_remove()`. Device matching is provided by `kxsd9_spi_id[]` and `kxsd9_of_match[]`; runtime PM is wired through `kxsd9_dev_pm_ops`.

## Control Flow
The SPI driver registers through `module_spi_driver(kxsd9_spi_driver)`. On bind, the probe path configures SPI mode, constructs the regmap capped at register `0x0e`, and passes the SPI device name from `spi_get_device_id(spi)->name` to the core. On unbind, the wrapper performs no local cleanup beyond forwarding removal to the core.

## Dependencies
This file depends on the Linux SPI, regmap, module, and device matching APIs. It depends directly on `kxsd9.h` for `kxsd9_common_probe()`, `kxsd9_common_remove()`, and `kxsd9_dev_pm_ops`.

## Integration Points
The wrapper imports the `IIO_KXSD9` namespace to consume symbols exported by `kxsd9.c`. Firmware integration is via OF compatible `kionix,kxsd9`; legacy board/device integration is via the SPI ID `kxsd9`.

## Risks
The wrapper assumes `spi_get_device_id(spi)` is valid when deriving the IIO name. The register map is intentionally small; future KXSD9 variants with registers above `0x0e` would need coordinated updates here and in the core.

## Test/Build Signals
Build linkage is signaled by `MODULE_IMPORT_NS("IIO_KXSD9")`, the SPI device table, the OF device table, and `module_spi_driver()`. Runtime smoke tests should cover probe failure on regmap allocation, successful IIO registration through the core, and removal/runtime PM handoff.
