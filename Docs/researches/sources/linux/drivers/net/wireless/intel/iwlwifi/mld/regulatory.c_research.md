# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/regulatory.c

## Purpose

This file initializes regulatory and platform power-limit data for the MLD driver. It reads BIOS/UEFI tables, configures SAR, Geo SAR, SGOM, PPAG, LARI, allowed AP types, and TAS, then sends the corresponding firmware commands when data is valid and supported.

## Important APIs/Data Structures

- `iwl_mld_get_bios_tables()` loads PPAG, WRDS, EWRD, WGDS, UATS, UNEB, and PHY filter data into firmware runtime state.
- `iwl_mld_config_sar_profile()` sends `REDUCE_TX_POWER_CMD` chain power tables for selected SAR profiles.
- `iwl_mld_init_sar()` applies default or selected SAR profiles and then Geo SAR offsets.
- `iwl_mld_init_sgom()` sends `SAR_OFFSET_MAPPING_TABLE_CMD` if SGOM is enabled.
- `iwl_mld_init_ppag()` sends platform antenna gain when approved.
- `iwl_mld_configure_lari()` builds and sends `LARI_CONFIG_CHANGE` from DSM/WBEM values.
- `iwl_mld_init_ap_type_tables()` sends MCC-to-AP-type mapping.
- `iwl_mld_init_tas()` sends TAS block-list/config data after firmware capability and vendor approval checks.

## Control Flow

BIOS table loading first reads GUID lock status, then PPAG, WRDS, optional EWRD/WGDS, UEFI UATS/UNEB, and PHY filters. SAR initialization chooses profile 1 by default unless both chain profiles are already selected, sends chain limits, and only sends Geo SAR when SAR data is usable. PPAG command construction branches on firmware command version 7 or 8 and verifies BIOS revision compatibility before sending.

LARI configuration accumulates many optional DSM/WBEM bitmaps, masks them unless firmware accepts raw DSM tables, returns early if every field is zero, then sends a version-sensitive command length. TAS reads a BIOS table, optionally adds US/Canada to the block list for unapproved vendors, and sends TAS config if firmware supports it.

## Dependencies

The file depends on ACPI, BIOS, UEFI, DMI, regulatory firmware APIs, firmware command-version and BIOS-revision lookup, `iwl_sar_*` helpers, PPAG/TAS approval helpers, and MLD host-command send helpers.

## Integration Points

Startup/init code calls the BIOS table loader and individual regulatory initializers before or during firmware configuration. `power.c` handles per-link 6 GHz TX constraints, while this file handles platform/regulatory tables sent to firmware globally.

## Risks

Many paths intentionally treat missing BIOS tables as non-fatal, so a failure log does not always mean driver init should stop. Command payload layout changes by firmware version; the code uses build-time offset checks and version-specific lengths. If WRDS is missing but WGDS exists, the code logs an error because Geo SAR cannot be used without base SAR. LARI command version 12 uses a truncated size, so adding fields must preserve version handling.

## Test/Build Signals

Build validates firmware struct layout through `BUILD_BUG_ON()` checks. Runtime logs under `IWL_DEBUG_RADIO()` show missing/invalid tables, PPAG values, LARI bitmaps, TAS approval state, and command failures. Tests should cover command versions 7/8, REDUCE_TX_POWER versions 10/11, LARI version 12 truncation, missing WRDS with WGDS, and TAS block-list expansion.
