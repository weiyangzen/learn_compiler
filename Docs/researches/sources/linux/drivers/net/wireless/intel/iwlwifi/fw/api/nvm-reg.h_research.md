# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/nvm-reg.h

## Purpose

This header defines iwlwifi firmware APIs for NVM access, regulatory information, MCC updates, PNVM initialization, TAS configuration, LARI/BIOS regulatory overrides, SAR offset mapping, and allowed AP type tables. It is the driver-firmware ABI for device identity and regulatory policy.

## Important APIs/Data Structures

- `enum iwl_regulatory_and_nvm_subcmd_ids` identifies `NVM_ACCESS_COMPLETE`, `LARI_CONFIG_CHANGE`, `NVM_GET_INFO`, `TAS_CONFIG`, `SAR_OFFSET_MAPPING_TABLE_CMD`, `MCC_ALLOWED_AP_TYPE_CMD`, and `PNVM_INIT_COMPLETE_NTFY`.
- NVM raw access uses `iwl_nvm_access_cmd`, `iwl_nvm_access_resp`, `enum iwl_nvm_access_op`, `enum iwl_nvm_access_target`, and `enum iwl_nvm_section_type`.
- `iwl_nvm_get_info_rsp_v3` and current `iwl_nvm_get_info_rsp` bundle general, MAC SKU, PHY SKU, and regulatory channel data.
- MCC updates are represented by `iwl_mcc_update_cmd`, response versions `iwl_mcc_update_resp_v3/v4/v8`, `iwl_mcc_chub_notif`, `enum iwl_mcc_update_status`, and `enum iwl_mcc_source`.
- TAS and BIOS data use `iwl_tas_config_cmd_common`, versions v3/v4/current, `iwl_bios_config_hdr`, and `bios_value_u32`.
- LARI changes use versioned `iwl_lari_config_change_cmd_v1/v6/v8/current` with feature bitmaps for 11ac/11ax/11be/11bn, UHB, UNII, EDT, 320 MHz, and BIOS source metadata.
- AP type and PNVM structures include `iwl_pnvm_init_complete_ntfy` and `iwl_mcc_allowed_ap_type_cmd*`.

## Control Flow

The driver can read or write NVM sections, then signal completion with `NVM_ACCESS_COMPLETE`. It can request summarized NVM/regulatory information with `NVM_GET_INFO`. Regulatory updates flow from MCC sources through `iwl_mcc_update_cmd` or CHUB notifications into response structures with channel profiles. Separately, BIOS/OEM policy is pushed through TAS, LARI, SAR offset mapping, and allowed AP type commands before or during regulatory setup.

## Dependencies

The file uses kernel endian integer types and `BIT()`. It is included by `power.h` for BIOS configuration helpers and SAR/TAS-related definitions. Many symbolic sources and statuses are consumed by regulatory and platform-policy code outside this header.

## Integration Points

It integrates with NVM parsing, regulatory domain selection, PNVM loading, BIOS/ACPI/UEFI policy ingestion, SAR/TAS/PPAG power policy, MCC source arbitration, 6 GHz AP type rules, and channel list construction.

## Risks

Regulatory ABI mistakes can enable wrong channels or disable valid ones. Flexible arrays in NVM and MCC responses require exact buffer sizing. LARI and TAS command versions carry similar but not identical policy fields, so firmware capability/version checks must select the right structure. Country-code constants and bitmap definitions must match firmware and BIOS table contracts.

## Test/Build Signals

Build signal comes from NVM/regulatory code compiling against these packed definitions. Runtime signals include successful `NVM_GET_INFO` parsing, valid MCC response status, expected channel counts and channel profiles, PNVM init notifications, and absence of firmware rejection for LARI/TAS/SAR/AP-type commands.
