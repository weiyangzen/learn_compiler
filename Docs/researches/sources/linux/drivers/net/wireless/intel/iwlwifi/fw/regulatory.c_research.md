# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/regulatory.c

## Purpose
`regulatory.c` centralizes firmware-runtime access to BIOS/UEFI regulatory data and helper logic for SAR, geographic SAR, PPAG, TAS, DSM/RFI, and puncturing policy.

## Important APIs/data structures
- BIOS table loader macros generate exported `iwl_bios_get_*()` functions for WRDS, EWRD, WGDS, PPAG, PHY filters, TAS, power limits, MCC, ECKV, WBEM, DSBR, and DSM.
- DMI allowlists: `dmi_ppag_approved_list[]` and `dmi_tas_approved_list[]`.
- SAR helpers: `iwl_sar_geo_support()`, `iwl_sar_geo_fill_table()`, and `iwl_sar_fill_profile()`.
- PPAG/TAS helpers: `iwl_is_ppag_approved()`, `iwl_bios_print_ppag()`, `iwl_is_tas_approved()`, `iwl_parse_tas_selection()`, and `iwl_add_mcc_to_tas_block_list()`.
- Policy helpers: `iwl_puncturing_is_allowed_in_bios()` and `iwl_rfi_is_enabled_in_bios()`.

## Control flow
Generated BIOS table loaders prefer UEFI only when the UEFI Wi-Fi GUID lock status allows it, then fall back to ACPI if UEFI retrieval fails. SAR geographic support is inferred from firmware serial version and selected hardware revision exceptions. Geographic SAR filling copies runtime `geo_profiles` into firmware command tables if enabled and supported.

Regular SAR profile filling validates profile numbers, rejects profile 0 because it would disable SAR, checks profile enabled flags, and fills per-chain/subband limits for each requested table. PPAG/TAS approval checks DMI allowlists. TAS selection parsing decodes bitfields based on table revision. RFI reads DSM config and treats only the all-enabled value as enabled; invalid partial-disable values are rejected.

## Dependencies
- ACPI and UEFI regulatory helpers from iwlwifi firmware support.
- Linux DMI matching.
- Runtime regulatory state in `struct iwl_fw_runtime`.
- Firmware version macros and hardware revision constants.

## Integration points
- Regulatory command builders call SAR/PPAG/TAS helpers when constructing firmware power/regulatory commands.
- BIOS table loaders abstract ACPI-vs-UEFI source choice for higher-level code.
- `debugfs.c` exposes selected regulatory-related firmware capabilities in `fw_info`.

## Risks
- DMI allowlists are policy-sensitive; missing or overly broad entries change regulatory behavior.
- SAR profile 0 rejection and disabled-profile return value `1` are semantic contracts callers must interpret correctly.
- UEFI lock-status gating determines whether UEFI data is trusted before ACPI fallback.
- Country-specific puncturing logic currently special-cases US and Canada.

## Test/build signals
- Test BIOS table retrieval with UEFI success, UEFI failure plus ACPI fallback, and both missing.
- Validate SAR geo support for serial versions 17, 29, 36, 38+ and relevant hardware revisions.
- Test DMI allowlist matches/non-matches, TAS revision decoding, TAS block-list overflow, US/Canada puncturing masks, and DSM RFI values 0, 3, and invalid 1/2.
