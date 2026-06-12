# Research: sources/linux/drivers/spi/spi-loongson-pci.c

## Purpose
`spi-loongson-pci.c` is the PCI bus wrapper for the shared Loongson SPI core. It enables supported PCI devices, maps BAR0, and delegates controller registration to `loongson_spi_init_controller()`.

## Important APIs/data structures
- `loongson_spi_pci_register()` is the PCI probe routine.
- `loongson_spi_devices[]` matches Loongson PCI device IDs `0x7a0b` and `0x7a1b`.
- `loongson_spi_pci_driver` binds the PCI id table and reuses `loongson_spi_dev_pm_ops`.

## Control flow
On PCI probe, the driver enables the PCI function through `pcim_enable_device()`, maps BAR0 with `pcim_iomap_region()`, then calls the core initializer. Any failure is reported with `dev_err_probe()`. Resource lifetime is managed by PCI devres helpers and the core's devm SPI registration.

## Dependencies
The wrapper depends on the PCI core, Loongson core header, and exported namespace `SPI_LOONGSON_CORE`. Source-visible module wiring uses `module_pci_driver(loongson_spi_pci_driver)`, `MODULE_DEVICE_TABLE(pci, loongson_spi_devices)`, and `MODULE_IMPORT_NS("SPI_LOONGSON_CORE")`.

## Integration points
The module registers a `pci_driver` named `loongson-spi-pci`, imports the Loongson core namespace, and exposes the common PM ops on the PCI bus driver.

## Risks
The wrapper assumes registers are in BAR0 and does no additional capability validation beyond PCI IDs. All functional behavior and SPI limitations come from the shared core.

## Test/build signals
Source-level build signals include the PCI-driver declaration, PCI device table, namespace import, and module metadata. Runtime signals are successful PCI probe, BAR mapping, and subsequent SPI controller registration. PCI suspend/resume should exercise the shared PM ops.
