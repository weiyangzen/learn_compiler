# Research: sources/linux/drivers/soc/tegra/fuse/tegra-apbmisc.c

## Purpose

This file initializes and exposes Tegra APBMISC and strapping register data. It provides chip ID, revision, platform type, strap, RAM code, and a Tegra194 SError masking helper used by fuse initialization and other Tegra platform code.

## Important APIs/data structures

- `apbmisc_base`, `chipid`, `strapping`, and `long_ram_code`: cached early register state.
- `tegra_read_chipid()`, `tegra_get_chip_id()`, `tegra_get_major_rev()`, `tegra_get_minor_rev()`, `tegra_get_platform()`: chip identity helpers.
- `tegra_is_silicon()`: distinguishes silicon from pre-silicon platforms for Tegra194 and later.
- `tegra_read_straps()` and `tegra_read_ram_code()`: expose boot strap values and RAM code extraction.
- `tegra194_miscreg_mask_serror()`: writes `ERD_ERR_CONFIG` to mask in-band CBB errors on Tegra194.
- `tegra_init_revision()`: fills `tegra_sku_info.revision`, `sku_id`, and `platform`.
- `tegra_init_apbmisc()` and `tegra_acpi_init_apbmisc()`: OF and ACPI resource discovery and early mapping paths.

## Control flow

OF boot calls `tegra_init_apbmisc()`, which finds an APBMISC-compatible node or falls back to legacy ARM physical addresses, resolves APBMISC and strap resources, maps them, reads chip ID and strap values, and records whether long RAM code extraction is enabled. ACPI boot uses `tegra_acpi_init_apbmisc()` to find the `NVDA2010` device, collect the first two memory resources, and feed the same mapping helper.

Fuse initialization later calls `tegra_init_revision()`, which decodes minor revision to a Tegra revision enum, handles Tegra20 A03 prime via spare fuse bits, reads the SKU fuse, and records platform type from APBMISC.

## Dependencies

The file depends on OF/ACPI resource discovery, MMIO mapping, Tegra common chip constants, the common fuse early read helpers, and global `tegra_sku_info`. The Tegra194 SError helper depends on OF machine compatibility.

## Integration points

The common fuse driver calls APBMISC init before reading fuses. Speedo and randomness code consume chip ID and straps. `tegra_soc_device_register()` uses platform/silicon information derived here. `tegra_read_ram_code()` is exported for memory/board policy consumers. Tegra194-specific error masking is exported for platform code that needs CBB SError behavior adjusted.

## Risks

Several public helpers warn if `chipid` has not been initialized but still return cached zero values, so incorrect ordering can look like chip ID zero. ACPI resource ordering is assumed: resource zero is APBMISC and resource one is straps. `tegra_init_apbmisc()` calls `of_property_read_bool()` even when using the legacy path where `np` may be null, relying on OF helper behavior. The Tegra194 mask helper rejects non-Tegra194 machines at runtime.

## Test/build signals

Useful signals include early boot logs without APBMISC mapping errors, correct SoC ID/revision in the common fuse/SoC device output, valid RAM code reads, and successful ACPI boot on supported Tegra194/234/241 systems. `tegra194_miscreg_mask_serror()` should return `-EPROBE_DEFER` before mapping and `-EOPNOTSUPP` on unsupported machines.
