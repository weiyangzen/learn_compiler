# Research: sources/linux/drivers/spi/spi-loongson-plat.c

## Purpose
`spi-loongson-plat.c` is the OF/platform wrapper for the shared Loongson SPI core. It maps the platform MMIO resource and delegates controller setup to `loongson_spi_init_controller()`.

## Important APIs/data structures
- `loongson_spi_platform_probe()` is the platform probe routine.
- `loongson_spi_id_table[]` matches `loongson,ls2k1000-spi`.
- `loongson_spi_plat_driver` supplies platform bus metadata and shared PM ops.

## Control flow
Probe maps resource 0 using `devm_platform_ioremap_resource()`, calls `loongson_spi_init_controller()`, and reports core initialization errors with `dev_err_probe()`. Removal is devm-managed through platform and SPI core resources.

## Dependencies
The wrapper depends on platform devices, OF match tables, MMIO resource helpers, and the `SPI_LOONGSON_CORE` exported namespace. Source-visible module wiring uses `module_platform_driver(loongson_spi_plat_driver)`, `MODULE_DEVICE_TABLE(of, loongson_spi_id_table)`, and `MODULE_IMPORT_NS("SPI_LOONGSON_CORE")`.

## Integration points
It registers the platform driver name `loongson-spi`, imports the shared Loongson core namespace, and attaches `loongson_spi_dev_pm_ops` to the platform bus driver.

## Risks
The wrapper has no device-specific quirks beyond the compatible string. Correct register mapping, clock availability, and transfer behavior are delegated to the core.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, namespace import, and module metadata. Runtime validation is a DT node with compatible `loongson,ls2k1000-spi`, successful resource mapping, and SPI controller creation via the shared core.
