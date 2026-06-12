# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/acpi.c

## Purpose

This file implements Intel iwlwifi ACPI and DSM readers. It discovers BIOS-provided Wi-Fi regulatory, SAR, geo, TAS, PPAG, PHY filter, UEFI lock, WBEM, DSBR, and DSM values, validates each package shape/revision, and stores the result in `struct iwl_fw_runtime`.

## Important APIs/data structures

- Generic helpers include `iwl_acpi_get_dsm_object()`, `iwl_acpi_get_dsm()`, `iwl_acpi_get_object()`, and Wi-Fi package lookup helpers.
- Exported readers include `iwl_acpi_get_mcc()`, `iwl_acpi_get_pwr_limit()`, `iwl_acpi_get_eckv()`, `iwl_acpi_get_wrds_table()`, `iwl_acpi_get_ewrd_table()`, `iwl_acpi_get_wgds_table()`, `iwl_acpi_get_tas_table()`, `iwl_acpi_get_ppag_table()`, `iwl_acpi_get_phy_filters()`, `iwl_acpi_get_guid_lock_status()`, `iwl_acpi_get_wbem()`, and `iwl_acpi_get_dsbr()`.
- `acpi_dsm_size[]` defines expected DSM function payload sizes for cache loading.

## Control flow

Most readers evaluate an ACPI method, locate the package whose domain is `ACPI_WIFI_DOMAIN`, validate revision and element types, then copy values into firmware runtime tables. WRDS/EWRD readers try the newest supported SAR revisions first, then parse per-chain/per-subband values. WGDS selects revision metadata, handles variable profile counts, and fills missing newer bands by copying compatible values. DSM reads are cached: the query bitmap is loaded once, valid functions are read and truncated to expected sizes, and later `iwl_acpi_get_dsm()` calls return cached values.

## Dependencies

The file depends on Linux ACPI APIs, GUID/DSM helpers, iwlwifi debug logging, BIOS constants and table structures from `fw/regulatory.h`, `fw/runtime.h`, and ACPI size/revision macros from `acpi.h`.

## Integration points

Firmware runtime initialization uses these readers to seed regulatory power limits, SAR profiles, geographic profiles, TAS settings, PPAG gains, PHY filters, and platform feature gates before firmware commands are built. Some functions are exported for other iwlwifi modules.

## Risks

BIOS tables are untrusted inputs. Every revision, package count, object type, numeric range, and destination array size must be validated before writing runtime state. Several readers prefer newer revisions and fall back to older ones; mistakes can silently ignore valid platform data. DSM caching marks the query bit valid even after failures, so callers must handle `-ENODATA` and stale absence cleanly.

## Test/build signals

Build signals require `CONFIG_ACPI` compilation against kernel ACPI APIs and iwlwifi runtime structures. Runtime signals include debug logs for loaded table revisions, expected `-ENOENT` on platforms without methods, populated `fwrt->sar_profiles`, `geo_profiles`, `ppag_chains`, `phy_filters`, and stable behavior when ACPI packages are malformed.
