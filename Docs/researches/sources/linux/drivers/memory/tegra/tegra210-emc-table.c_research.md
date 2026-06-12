# Research: sources/linux/drivers/memory/tegra/tegra210-emc-table.c

## Purpose

This file provides reserved-memory handling for Tegra210 EMC timing tables. It maps reserved memory regions declared as `"nvidia,tegra210-emc-table"` into the EMC driver's address space and assigns the first table as nominal timings and the second compatible table as derated timings.

## Important APIs/data structures

- `TEGRA_EMC_MAX_FREQS` limits scanning to 16 timing entries.
- `tegra210_emc_table_device_init()` maps the reserved memory with `memremap()`, counts entries until a zero `revision`, and assigns `emc->nominal` or `emc->derated`.
- `tegra210_emc_table_device_release()` unmaps the table and warns if the released mapping does not match the EMC driver's assigned nominal or derated pointer.
- `tegra210_emc_table_init()` logs the reserved-memory base and size.
- `tegra210_emc_table_ops` wires init, device-init, and release callbacks into the reserved-memory framework.
- `RESERVEDMEM_OF_DECLARE()` registers the compatible string.

## Control flow

At reserved-memory initialization, the framework calls `tegra210_emc_table_init()` for matching nodes. When the Tegra210 EMC device requests a named reserved-memory region, `tegra210_emc_table_device_init()` retrieves `struct tegra210_emc` from device driver data, maps the raw timing table, counts valid entries, and assigns it. If a nominal table is already present, the new table is treated as derated and must contain the same number of entries. Extra tables are warned about and left mapped only as private reserved-memory state. Device release later unmaps the stored private mapping.

## Dependencies

The file depends on Linux OF reserved-memory APIs and local `tegra210-emc.h` for `struct tegra210_emc` and `struct tegra210_emc_timing`. It assumes the Tegra210 EMC core has already stored driver data before calling `of_reserved_mem_device_init_by_name()`.

## Integration points

The Tegra210 EMC core calls `of_reserved_mem_device_init_by_name()` for `"nominal"` and `"derated"` regions. This file fills `emc->nominal`, `emc->derated`, and `emc->num_timings`, which the core then validates and attaches to the clock provider. `rmem->priv` carries the mapping pointer back to the release callback.

## Risks

The entry count depends on a zero `revision` sentinel within the first 16 entries; malformed reserved memory without a sentinel is treated as full length. Derated tables must match nominal entry count exactly or device init fails. The code maps reserved memory write-back, so table memory must be safe to access as normal cached memory. Extra tables only warn, which may hide configuration mistakes if device-tree names are wrong.

## Test/build signals

Build requires `CONFIG_OF_RESERVED_MEM` support and the Tegra210 EMC type definitions. Runtime validation should confirm reserved-memory nodes with compatible `"nvidia,tegra210-emc-table"` are discovered, nominal and derated regions map successfully, entry counts match, and `of_reserved_mem_device_release()` unmaps without warnings. The Tegra210 EMC probe is the main integration test because it fails if nominal table mapping or validation fails.
