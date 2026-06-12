# Research: sources/linux/include/soc/tegra/fuse.h

## Purpose

This header exposes Tegra fuse, strap, chip-identification, SKU, speedo, and platform-detection interfaces. It gives common Tegra code and drivers a stable way to query SoC generation and manufacturing calibration data.

## Important APIs/data structures

- Chip ID constants: `TEGRA20`, `TEGRA30`, `TEGRA114`, `TEGRA124`, `TEGRA132`, `TEGRA210`, `TEGRA186`, `TEGRA194`, `TEGRA234`, `TEGRA241`, and `TEGRA264`.
- Fuse offsets: `TEGRA_FUSE_SKU_CALIB_0`, `TEGRA30_FUSE_SATA_CALIB`, and `TEGRA_FUSE_USB_CALIB_EXT_0`.
- `enum tegra_revision`: revision identifiers from unknown through A04.
- `enum tegra_platform`: silicon, FPGA, simulation, VDK/VSP, and related platform classes.
- `struct tegra_sku_info`: global SKU and process/speedo/IDDQ data for CPU, SoC, and GPU domains plus revision and platform.
- APIs: `tegra_read_straps()`, `tegra_read_ram_code()`, `tegra_fuse_readl()`, `tegra_read_chipid()`, `tegra_get_chip_id()`, `tegra_get_platform()`, `tegra_is_silicon()`, `tegra194_miscreg_mask_serror()`, and `tegra_soc_device_register()`.

## Control flow

Early Tegra fuse code populates the global `tegra_sku_info` and implements raw fuse/strap/chip-ID reads. Drivers later call the exported helpers to select SoC-specific tables, calibration values, speed bins, or platform-specific workarounds. `tegra_soc_device_register()` publishes SoC identity to the Linux device model.

## Dependencies

The header includes Linux types and excludes C declarations from assembly with `__ASSEMBLY__`. Real implementations require `CONFIG_ARCH_TEGRA`; otherwise stubs return zero, `false`, or `-ENODEV`, and a private unused `tegra_sku_info` object satisfies references in non-Tegra builds.

## Integration points

Tegra SoC drivers, PMC, clocks, regulators, USB/SATA calibration consumers, and device-registration code use this header to identify hardware and apply SoC-specific behavior. Existing Tegra fuse driver reports under `drivers/soc/tegra/fuse` are the likely implementation side for these declarations.

## Risks

Fuse values are hardware identity and calibration data, so wrong offsets or misinterpreted speedo/process IDs can cause incorrect voltage, clock, or feature decisions. Stubs returning zero can look like a valid low-valued ID if callers forget to guard for non-Tegra builds. `tegra194_miscreg_mask_serror()` has a stub returning `false` despite an `int` signature, so callers should treat it as a status code only through documented behavior.

## Test/build signals

Build signals include `CONFIG_ARCH_TEGRA` enabled and disabled, plus assembly inclusion. Runtime signals include correct SoC ID and revision in registered SoC devices, plausible SKU/speedo values, successful calibration reads for USB/SATA users, and no unexpected `-ENODEV` from `tegra_fuse_readl()` on Tegra hardware.
