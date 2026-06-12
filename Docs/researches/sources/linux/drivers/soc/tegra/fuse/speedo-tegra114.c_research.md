# Research: sources/linux/drivers/soc/tegra/fuse/speedo-tegra114.c

## Purpose

This file classifies Tegra114 silicon into CPU and SoC speedo/process bins using SKU, revision, and fuse values. The results populate `tegra_sku_info` for voltage, clock, and platform policy consumers.

## Important APIs/data structures

- `tegra114_init_speedo_data()`: public init routine called by the Tegra114 fuse descriptor.
- `rev_sku_to_speedo_ids()`: maps SKU and revision to CPU/SoC speedo IDs and threshold table index.
- `cpu_process_speedos` and `soc_process_speedos`: threshold tables with two process corners per threshold index.
- Fuse offsets `0x12c`, `0x134`, `0x26c`, and `0x270`: provide speedo values and A01 adjustment bits.

## Control flow

The fuse driver initializes revision and SKU first, then calls `tegra114_init_speedo_data()`. This validates table sizes at build time, maps the SKU to speedo IDs and a threshold index, reads CPU and SoC speedo fuse values, adjusts the CPU speedo by adding 1024, then walks each threshold table to assign `cpu_process_id` and `soc_process_id`.

On A01 silicon, `rev_sku_to_speedo_ids()` reads two additional fuses and can force `cpu_speedo_id` to zero when those bits are unset.

## Dependencies

The file depends on early fuse reads, `struct tegra_sku_info`, Tegra revision constants, and Linux build/runtime diagnostic helpers. It is compiled behind `CONFIG_ARCH_TEGRA_114_SOC` through the descriptor declarations.

## Integration points

`tegra114_fuse_soc` in `fuse-tegra30.c` references this routine as its `speedo_init` hook. The populated process and speedo IDs are later consumed by Tegra voltage/clock policy code and exposed through common SKU logs.

## Risks

Unknown SKUs fall back to speedo ID zero and threshold index zero after logging an error, which keeps boot moving but may select conservative or wrong operating points. Threshold tables have only two corners, so off-by-one errors in comparison semantics would directly affect process IDs. Hard-coded fuse offsets are hardware-specific and must stay aligned with the Tegra114 fuse map.

## Test/build signals

Build coverage requires the Tegra114 architecture option. Runtime signals include no `Tegra Unknown SKU` errors for supported boards, plausible `tegra_sku_info` process IDs, and stable voltage/clock behavior under DVFS consumers that rely on speedo data.
