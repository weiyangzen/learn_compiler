# Research: sources/linux/drivers/soc/tegra/fuse/fuse-tegra30.c

## Purpose

This file implements the common Tegra30-and-newer MMIO fuse read path and declares SoC-specific fuse descriptors for Tegra30, Tegra114, Tegra124/Tegra132, Tegra210, Tegra186, Tegra194, Tegra234, and Tegra241. It also defines NVMEM cells, lookup tables, keepout ranges, fuse sizes, spare offsets, and speedo hooks for these SoCs.

## Important APIs/data structures

- `tegra30_fuse_read_early()` and `tegra30_fuse_read()`: direct MMIO fuse read helpers using `FUSE_BEGIN + offset`; runtime reads bracket MMIO with runtime PM.
- `tegra30_fuse_init()`: shared init hook that installs read callbacks, initializes revision, runs optional `speedo_init`, and adds manufacturing/randomness data.
- `tegra30_fuse_add_randomness()`: mixes SKU, straps, chip ID, process/speedo IDs, and manufacturing fuse fields into kernel randomness.
- `struct nvmem_cell_info` arrays: expose calibration cells such as thermal sensors, XUSB pad calibration, SATA calibration, GPU calibration, and GPU PDI/config fuses.
- `struct nvmem_cell_lookup` arrays: connect named NVMEM cells to concrete device IDs and connection IDs.
- `struct nvmem_keepout` arrays: hide unreadable or reserved fuse address ranges on newer Tegra generations.
- Exported descriptors such as `tegra30_fuse_soc`, `tegra114_fuse_soc`, `tegra124_fuse_soc`, `tegra210_fuse_soc`, `tegra186_fuse_soc`, `tegra194_fuse_soc`, `tegra234_fuse_soc`, and `tegra241_fuse_soc`.

## Control flow

For supported SoCs, common fuse early init calls the descriptor's `init` hook, which sets `read_early` and `read`, initializes chip revision/SKU data, optionally invokes the SoC speedo initializer, and contributes fuse data to kernel entropy. Later NVMEM registration in the common driver consumes this file's descriptor fields: `info` determines size/read/spare offsets, `cells` define readable named regions, `lookups` bind those cells to consumers, and `keepouts` restrict exposed raw ranges.

The runtime read path resumes the fuse device, reads the requested word from MMIO, and drops the runtime PM reference. Unlike Tegra20, no APBDMA setup is required.

## Dependencies

The file depends on the common fuse singleton and `tegra_sku_info`, runtime PM, NVMEM provider structures, Tegra public fuse/common headers, and speedo initializers from the corresponding `speedo-tegra*.c` files. Configuration guards determine which descriptor blocks compile.

## Integration points

The common driver selects these descriptors through DT compatibles such as `"nvidia,tegra210-efuse"` or through ACPI chip-ID dispatch for newer SoCs. NVMEM consumers include thermal sensors, XUSB pad controllers, SATA, GPU, and platform code needing calibration/config fuses. `clk_suspend_on` informs common suspend handling; Tegra124 uses `true` to keep the fuse clock available across suspend paths that need RAM re-repair.

## Risks

Cell offsets and keepout ranges are hardware ABI: mistakes can expose reserved fuses or break calibration consumers. `tegra30_fuse_read()` returns zero on runtime PM resume failure, which may be indistinguishable from a valid zero-valued fuse. Descriptor coverage is conditional on architecture Kconfig symbols, so missing config options can silently remove compatibles. Tegra241 has a very large fuse size and broad keepout, increasing the importance of NVMEM range validation.

## Test/build signals

Build signals are the `CONFIG_ARCH_TEGRA_*_SOC` guards for each descriptor. Runtime signals include successful NVMEM registration, resolved NVMEM cells for thermal/XUSB/SATA/GPU devices, expected `Tegra Revision` and speedo logs, and absence of NVMEM keepout access warnings. Device-tree compatible matching for each SoC is the primary integration test.
