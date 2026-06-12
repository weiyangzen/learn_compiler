# Research: sources/linux/drivers/soc/tegra/fuse/speedo-tegra124.c

## Purpose

This file computes Tegra124/Tegra132 CPU, GPU, and SoC speedo IDs, speedo values, IDDQ values, and process IDs from fuse data. It feeds global SKU data used by DVFS, power, and thermal policy.

## Important APIs/data structures

- `tegra124_init_speedo_data()`: public init routine used by the Tegra124/Tegra132 fuse descriptor.
- `rev_sku_to_speedo_ids()`: maps supported SKU IDs to CPU, GPU, and SoC speedo IDs plus threshold table index.
- `cpu_process_speedos`, `gpu_process_speedos`, `soc_process_speedos`: two-entry threshold tables for process ID classification.
- Fuse offsets for CPU speedo, GPU speedo stored in `FUSE_CPU_SPEEDO_2`, SoC speedo, CPU IDDQ, and related IDDQ/FT fields.

## Control flow

The function reads the primary CPU speedo fuse first. If it is zero, it warns and returns because unfused speedo data is not usable. It then reads the GPU speedo from the CPU speedo 2 fuse and the SoC speedo from `FUSE_SOC_SPEEDO_0`, maps SKU to speedo IDs and threshold index, reads CPU IDDQ, and walks GPU, CPU, and SoC threshold tables to assign process IDs. It logs GPU speedo ID/value at debug level.

## Dependencies

The file depends on early fuse access, `struct tegra_sku_info`, SKU/revision data initialized by the common fuse code, Linux diagnostics, and build-time `BUILD_BUG_ON()` checks that table dimensions match enum counts.

## Integration points

`tegra124_fuse_soc` uses this as `speedo_init` for Tegra124 and Tegra132. The process and speedo fields influence downstream OPP/voltage decisions and appear in common fuse boot diagnostics. GPU-specific speedo fields integrate with GPU operating point policy.

## Risks

Unknown SKUs log an error and retain default speedo IDs, which may not match actual silicon. A zero CPU speedo aborts without filling later fields, so consumers must tolerate defaults. The file defines several fuse offsets that are not all read here, making future changes susceptible to confusion between CPU, GPU, SoC, and IDDQ fuse words.

## Test/build signals

Build coverage comes from `CONFIG_ARCH_TEGRA_124_SOC` or `CONFIG_ARCH_TEGRA_132_SOC`. Runtime indicators include absence of `Speedo value not fused` warnings on production hardware, expected GPU debug speedo logs, and correct OPP/regulator behavior on Tegra124/Tegra132 boards.
