# Research: sources/linux/drivers/soc/tegra/fuse/speedo-tegra30.c

## Purpose

This file derives Tegra30 CPU and SoC speedo IDs and process IDs from SKU, package, revision, ATE program version, and speedo calibration fuses. It supports a wide range of Tegra30 SKU/package threshold combinations.

## Important APIs/data structures

- `tegra30_init_speedo_data()`: public initializer referenced by the Tegra30 fuse descriptor.
- `fuse_speedo_calib()`: reads CPU/G and LP speedo calibration fuse data, applies scaling, and handles low-bit repair based on ATE program version.
- `rev_sku_to_speedo_ids()`: maps chip revision, SKU ID, and package ID to CPU/SoC speedo IDs and a global threshold index.
- `cpu_process_speedos` and `soc_process_speedos`: threshold tables with twelve rows matching `THRESHOLD_INDEX_COUNT`.
- Spare-bit constants for speedo low-bit repair on newer ATE versions.

## Control flow

`tegra30_init_speedo_data()` validates table dimensions, maps revision/SKU/package to speedo IDs and threshold row, reads calibrated CPU and SoC speedo values, logs them, and then walks the selected CPU and SoC threshold rows. The process ID is assigned as `i - 1`, so out-of-range low values produce `-1`; those are corrected to process ID zero and speedo ID one with warnings.

`fuse_speedo_calib()` reads a combined speedo calibration register, multiplies both halves by four, reads ATE version, and either appends repaired low bits from spare fuses or forces the low bits to `0x3` for older ATE versions.

## Dependencies

The file depends on early fuse reads, spare fuse reads, SKU/revision data from common initialization, package information in fuses, and Linux diagnostics/build assertions.

## Integration points

`tegra30_fuse_soc.speedo_init` calls this file. The output feeds common SKU logs and downstream voltage/clock policy, including Tegra30 regulator coupling that uses `cpu_speedo_id` and `soc_speedo_id` for nominal voltage choices.

## Risks

The global `threshold_index` is `__initdata`; the flow is safe during init but not reusable later. SKU/package mapping is complex, and unsupported package IDs only log errors without fully resetting all fields. The `i - 1` process assignment is subtle and depends on threshold table semantics. Unknown revisions/SKUs fall back to threshold index zero, which may be wrong for new silicon.

## Test/build signals

Build coverage requires `CONFIG_ARCH_TEGRA_3x_SOC`. Runtime signals include ATE program version debug logs, CPU/core speedo debug values, no unknown SKU/package/chip revision warnings on supported boards, and regulator/OPP behavior matching expected Tegra30 speedo IDs.
