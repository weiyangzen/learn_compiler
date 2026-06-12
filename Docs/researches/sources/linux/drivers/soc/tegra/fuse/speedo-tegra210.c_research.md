# Research: sources/linux/drivers/soc/tegra/fuse/speedo-tegra210.c

## Purpose

This file classifies Tegra210 CPU, GPU, and SoC speedo/process data. It accounts for multiple speedo fuse revisions, applies revision-specific calibration formulas, and maps SKU IDs to speedo ID groups.

## Important APIs/data structures

- `tegra210_init_speedo_data()`: public initializer used by the Tegra210 fuse descriptor.
- `get_speedo_revision()`: reads spare fuse bits 2 through 4 to determine speedo fusing revision.
- `rev_sku_to_speedo_ids()`: maps chip revision and SKU to CPU/GPU/SoC speedo IDs.
- `get_process_id()`: generic threshold lookup returning the first process corner whose threshold exceeds a value.
- `cpu_process_speedos`, `gpu_process_speedos`, and `soc_process_speedos`: threshold tables for two CPU/GPU corners and three SoC corners.

## Control flow

The initializer reads three CPU speedo fuse words and three SoC speedo fuse words. It determines speedo revision, logs it, then chooses raw values directly for revision 3 and later, applies calibration formulas for revision 2, or uses legacy defaults for older revisions. If any resulting CPU/GPU/SoC speedo value is non-positive, it warns and returns.

After value calculation, it maps SKU/revision to speedo IDs and a threshold index, then classifies GPU, CPU, and SoC process IDs by calling `get_process_id()` against the selected threshold rows.

## Dependencies

The file depends on early fuse reads, spare-bit reads, global SKU revision/SKU values, Linux diagnostics, and build-time table size checks. It is enabled by the Tegra210 architecture configuration.

## Integration points

`tegra210_fuse_soc.speedo_init` points here. The generated CPU/GPU/SoC speedo IDs and values feed OPP, regulator, thermal, and GPU policy code. The common fuse driver logs the resulting SKU/process data after this initializer runs.

## Risks

Unknown SKU handling logs an error but keeps default IDs, which can underfit future parts. The `speedo_rev` parameter is currently not used inside `rev_sku_to_speedo_ids()`, so SKU mapping depends only on chip revision and SKU. `get_process_id()` can return `-EINVAL` if a table lacks a matching threshold, and those negative process IDs may surprise downstream users if not expected.

## Test/build signals

Build coverage requires `CONFIG_ARCH_TEGRA_210_SOC`. Runtime signals include the `Speedo Revision` info log, no `speedo value not fused` warning, expected GPU speedo debug output, and stable CPU/GPU/SoC OPP behavior on Tegra210 systems.
