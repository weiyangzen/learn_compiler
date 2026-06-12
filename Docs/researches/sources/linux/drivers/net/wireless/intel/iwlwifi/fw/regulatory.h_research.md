# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/regulatory.h

## Purpose
This header defines the shared regulatory and BIOS/UEFI table contract for iwlwifi firmware runtime code. It describes SAR, geographic SAR, PPAG, TAS, DSM, MCC, power-limit, puncturing, DSBR, and PHY-filter data that are read from platform firmware and later sent to firmware commands.

## Important APIs/Data Structures
Key limits include `BIOS_SAR_MAX_PROFILE_NUM`, `BIOS_SAR_MAX_SUB_BANDS_NUM`, `BIOS_GEO_MAX_PROFILE_NUM`, `BIOS_GEO_MAX_NUM_BANDS`, and `BIOS_PPAG_MAX_SUB_BANDS_NUM`. Core structures are `struct iwl_sar_profile`, `struct iwl_geo_profile`, `struct iwl_ppag_chain`, `struct iwl_tas_data`, and `struct iwl_tas_selection_data`. `enum iwl_dsm_funcs` names DSM functions for SRD, 6E, regulatory config, 11ax/11be/11bn enablement, UNII-4/UNII-9, force-disabled channels, energy detection, RFI config, and other platform controls.

The header declares BIOS-facing helpers such as `iwl_bios_get_wrds_table`, `iwl_bios_get_wgds_table`, `iwl_bios_get_ppag_table`, `iwl_bios_get_tas_table`, `iwl_bios_get_dsm`, and `iwl_bios_get_phy_filters`, plus conversion helpers like `iwl_sar_fill_profile`, `iwl_sar_geo_fill_table`, `iwl_parse_tas_selection`, and `iwl_puncturing_is_allowed_in_bios`.

## Control Flow
The header itself has no executable control flow. It establishes a common shape for platform data: table readers populate fields in `struct iwl_fw_runtime`, validation helpers interpret masks and revisions, and later firmware command builders consume the normalized SAR, GEO, PPAG, TAS, DSM, and filter state.

## Dependencies
It depends on firmware API headers for commands, power, PHY, config, NVM regulatory definitions, and `iwl-trans.h`. The declarations use `struct iwl_fw_runtime`, `struct iwl_per_chain_offset`, `struct iwl_phy_specific_cfg`, `struct iwl_sar_offset_mapping_cmd`, and WTAS constants supplied by included firmware API headers.

## Integration Points
`fw/runtime.h` embeds the SAR/GEO/PPAG/TAS/DSM state defined here. UEFI and ACPI readers use these declarations to populate runtime state. MVM/MLD regulatory setup can use the exported helpers to build firmware payloads and decide whether platform-approved features such as PPAG, TAS, puncturing, or RFI are enabled.

## Risks
Most values are firmware and platform ABI limits; changing sizes, masks, or enum indexes can desynchronize ACPI/UEFI readers, runtime storage, and firmware commands. DSM function numbers are externally meaningful. Bounds such as PPAG gain ranges and GEO profile counts must be enforced by implementations because this header only declares the contract.

## Test/Build Signals
Build signals are compile coverage of ACPI/UEFI regulatory readers and firmware command users. Runtime validation should cover valid and invalid SAR/GEO/PPAG/TAS revisions, DSM function masking, China MCC handling, puncturing policy, RFI disable bits, and buffer bounds for max profile/subband counts.
