# Research: sources/linux/drivers/mtd/spi-nor/sysfs.c

## Purpose
This file exposes SPI NOR identification metadata under a `spi-nor` sysfs attribute group. It provides readable attributes for manufacturer, part name, JEDEC ID, and raw SFDP data when available.

## Important APIs/data structures
The sysfs attributes are `manufacturer`, `partname`, `jedec_id`, and binary `sfdp`. The exported object is `spi_nor_sysfs_groups[]`. Visibility callbacks hide attributes when the corresponding `struct spi_nor` fields are absent.

## Control flow
Each show/read callback resolves `device -> spi_device -> spi_mem -> spi_nor`, then formats data from `nor->manufacturer`, `nor->info`, `nor->id`, or `nor->sfdp`. The attribute group calls `spi_nor_sysfs_is_visible()` and `spi_nor_sysfs_is_bin_visible()` so absent metadata does not create empty files.

## Dependencies
The file depends on SPI, SPI memory, sysfs, and SPI NOR core driver data conventions. `memory_read_from_buffer()` handles bounded reads for binary SFDP output.

## Integration points
The SPI NOR core attaches `spi_nor_sysfs_groups` to devices, making identification data available to userspace diagnostics and test tools. SFDP exposure helps verify parser input without adding device-specific debug code.

## Risks
The callbacks assume SPI driver data is populated consistently; invalid driver data would dereference bad pointers. SFDP binary size is derived from `num_dwords`, so corrupted `nor->sfdp` state would expose incorrect bounds.

## Test/build signals
A built and probed SPI NOR device should show `/sys/.../spi-nor/manufacturer`, `partname`, and `jedec_id` when data exists, plus `sfdp` only when SFDP was stored. Attribute absence is expected for missing metadata.
