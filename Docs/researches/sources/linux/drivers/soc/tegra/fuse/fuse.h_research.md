# Research: sources/linux/drivers/soc/tegra/fuse/fuse.h

## Purpose

This private header defines the internal contract between the Tegra common fuse driver, SoC-specific fuse descriptor files, APBMISC helpers, and speedo initialization files. It centralizes the `struct tegra_fuse` runtime state and `struct tegra_fuse_soc` descriptor shape used across the fuse subsystem.

## Important APIs/data structures

- `struct tegra_fuse_info`: per-SoC raw fuse read function, total NVMEM size, and spare-bit base offset.
- `struct tegra_fuse_soc`: per-SoC descriptor with early init, speedo init, optional probe hook, NVMEM cells/lookups/keepouts, SoC sysfs attribute group, and suspend clock policy.
- `struct tegra_fuse`: common driver state including device, MMIO base/physical address, clock, reset, early/runtime read callbacks, SoC descriptor, Tegra20 APBDMA resources, NVMEM device, and copied lookup table.
- APBMISC/revision helpers: `tegra_init_revision()`, `tegra_init_apbmisc()`, `tegra_acpi_init_apbmisc()`, `tegra_get_major_rev()`, and `tegra_get_minor_rev()`.
- Early fuse helpers: `tegra_fuse_read_spare()` and `tegra_fuse_read_early()`.
- Conditional speedo and SoC descriptor declarations for Tegra20 through Tegra241.

## Control flow

Common initialization uses `struct tegra_fuse_soc` to select SoC-specific behavior, calls its `init()` hook to populate read callbacks and SKU data, optionally calls its `probe()` hook during platform probe, and registers NVMEM according to `info`, `cells`, `lookups`, and `keepouts`. Speedo source files implement the conditionally declared `tegra*_init_speedo_data()` functions, and fuse source files export the matching SoC descriptors.

## Dependencies

The header depends on Linux DMAengine types for the Tegra20 APBDMA state, NVMEM forward declarations, Tegra public SKU information from `<soc/tegra/fuse.h>` through includers, and architecture Kconfig symbols to expose only compiled descriptors.

## Integration points

This header is included by all listed fuse and speedo implementation files. It is the private linkage point to `tegra-apbmisc.c`, which fills chip identity and revision data. The exported descriptor declarations are consumed by `fuse-tegra.c`'s OF/ACPI match logic.

## Risks

Because this header defines shared structures used by multiple SoC files, field layout changes affect every descriptor and the common driver. Conditional declarations must match the Kconfig guards around definitions or builds can fail for specific Tegra configurations. The `read` callback in `tegra_fuse_info` duplicates `tegra_fuse.read`, so descriptor and runtime callback consistency matters.

## Test/build signals

The strongest signal is all relevant Tegra architecture configurations compiling without missing symbols. Runtime validation is indirect: early SKU initialization, NVMEM registration, APBDMA setup on Tegra20, and sysfs SoC attributes all depend on this header's contracts being consistent.
