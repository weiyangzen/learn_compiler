# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/power.h

## Purpose

This header defines iwlwifi firmware power-management and TX-power-limit ABIs. It covers LTR, legacy/device/MAC power save tables, uAPSD misbehavior notifications, device and per-chain TX power reduction, geo/SAR offsets, PPAG, beacon filtering/abort defaults, and 6 GHz AP TX power constraints.

## Important APIs/Data Structures

- LTR configuration uses `enum iwl_ltr_config_flags`, `iwl_ltr_config_cmd_v1`, and current `iwl_ltr_config_cmd`.
- Runtime power save uses `enum iwl_power_flags`, `iwl_powertable_cmd`, `enum iwl_device_power_flags`, `iwl_device_power_cmd`, and `iwl_mac_power_cmd`.
- `iwl_uapsd_misbehaving_ap_notif` reports AP uAPSD problems.
- TX power reduction uses `enum iwl_dev_tx_power_cmd_mode`, `iwl_dev_tx_power_common`, versioned `iwl_dev_tx_power_cmd_v3/v4/v5/v8/v9/v10/v11`, and the multiversion wrapper structs.
- Geographic and platform antenna power data is represented by `iwl_per_chain_offset`, versioned `iwl_geo_tx_power_profiles_cmd_*`, `iwl_geo_tx_power_profiles_cmd` union, `iwl_geo_tx_power_profiles_resp`, `enum iwl_ppag_flags`, and `union iwl_ppag_table_cmd`.
- SAR/AP constraints include `iwl_sar_offset_mapping_cmd`, `enum iwl_6ghz_ap_type`, and `iwl_txpower_constraints_cmd`.
- Beacon filtering uses `iwl_beacon_filter_cmd` and many default/min/max macros plus `IWL_BF_CMD_CONFIG*` initializer helpers.

## Control Flow

Power setup can happen at device level, MAC level, and regulatory/platform level. The driver programs LTR, device power flags, per-MAC power tables, and beacon filtering based on current operating state. TX power control is mode-driven: set link/device/chains/ACK/SAR timer/default table through `set_mode` and the matching versioned payload. Geo, SAR, PPAG, and AP TX constraints are pushed to firmware when regulatory or BIOS/platform policy changes.

## Dependencies

The header includes `nvm-reg.h` for BIOS configuration helpers such as `iwl_bios_config_hdr` and `bios_value_u32`. It uses kernel endian integer types, `BIT()`, and `cpu_to_le32()` in initializer macros.

## Integration Points

It integrates with power-save policy, WoWLAN/D3 behavior, uAPSD, Bluetooth coexistence-sensitive flags, regulatory NVM/LARI/TAS policy, SAR timers, 6 GHz AP type constraints, beacon filtering, and PHY command dispatch for PPAG/per-chain/AP power commands.

## Risks

This is a high-risk ABI because wrong power-limit tables can violate regulatory/platform constraints or overly restrict performance. Many arrays change dimensions by version (`IWL_NUM_SUB_BANDS_*`, chain table counts, geo profile counts), so firmware version checks are critical. Beacon filter initializer macros depend on exact suffix names. Unit mismatches are possible: some fields use seconds, microseconds, milliseconds, 1/8 dBm, or 0.5 dB steps.

## Test/Build Signals

Build validation requires all users compile with the selected command versions and initializer macros. Runtime signals include accepted power commands, expected sleep/keepalive behavior, uAPSD misbehavior notifications, correct SAR timer fallback, valid PPAG/geo responses, and regulatory test confirmation for TX power constraints.
