# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/scan.h

## Purpose

`scan.h` defines the firmware command and notification ABI for iwlwifi scanning. It covers legacy LMAC scan commands, UMAC scan commands, scheduled/offloaded scan profile matching, scan configuration, abort/start/complete notifications, per-channel results, and channel survey information. The file is the contract between host scan orchestration and firmware scan engines.

## Important APIs and Data Structures

- `iwl_scan_subcmd_ids` names scan-related subcommands such as UMAC scan, scan config, offload profile config, and channel survey.
- Basic scan inputs include `iwl_ssid_ie`, direct SSID limits, short SSID and BSSID arrays, blocklist entries in `iwl_scan_offload_blocklist`, and profile matching structures `iwl_scan_offload_profile*`.
- LMAC scan ABI uses `iwl_scan_req_lmac`, `iwl_scan_req_tx_cmd`, `iwl_scan_channel_cfg_lmac`, `iwl_scan_probe_req*`, `iwl_scan_schedule_lmac`, `iwl_scan_channel_opt`, and `iwl_mvm_lmac_scan_flags`.
- UMAC scan ABI uses `iwl_scan_config_v1`, `iwl_scan_config_v2`, `iwl_scan_config`, `iwl_scan_req_umac`, `iwl_scan_req_umac_v12/v17/v18`, `iwl_scan_general_params_v11`, `iwl_scan_channel_params_v4/v7/v8`, `iwl_scan_probe_params_v3/v4`, and `iwl_scan_periodic_parms_v1`.
- Priority and behavior are expressed through `iwl_scan_priority`, `iwl_scan_priority_ext`, `iwl_umac_scan_flags`, `iwl_umac_scan_general_flags`, `iwl_umac_scan_general_flags2`, and `iwl_umac_scan_general_flags_v2`.
- Notifications include `iwl_scan_results_notif`, `iwl_lmac_scan_complete_notif`, `iwl_periodic_scan_complete`, `iwl_umac_scan_start`, `iwl_umac_scan_complete`, `iwl_umac_scan_iter_complete_notif`, profile match query results, and `iwl_umac_scan_channel_survey_notif`.

## Control Flow

The implied flow starts with a global scan configuration command describing supported channels, chains, rates, dwell defaults, and broadcast station identity. A scan request then supplies general flags, dwell/out-of-channel timing, per-channel configuration, periodic schedule, probe request segments, direct SSIDs, short SSIDs, and BSSID filters. Firmware emits start notifications when requested, per-channel or per-iteration results depending on flags, match/offload notifications for scheduled scans, and a final complete notification with status and EBS state. Abort uses `iwl_umac_scan_abort` and reports success, in-progress, or not-found status.

## Dependencies

The header depends on firmware TX command flags and rate encodings for active probe transmission, RXON flags and filter flags for legacy scan behavior, MAC/link IDs from the wider iwlwifi firmware API, and kernel endian types. UMAC structures also depend on firmware API version selection because fixed-size prefixes and trailing variable data change between versions.

## Integration Points

Scan requests integrate with cfg80211/mac80211 scan APIs, firmware command dispatch, channel context management, auxiliary station setup, off-channel scheduling, probe request template generation, scheduled scan profile matching, 6 GHz/UHB discovery behavior, and survey/statistics reporting. The scan UID fields provide the join key for start, abort, iteration complete, and final complete notifications.

## Risks

This header has many versioned command formats and variable-length tails, so incorrect size selection is the largest risk. Channel count limits, probe request segment offsets, direct SSID bitmaps, short SSID/BSSID counts, 6 GHz flags, dwell budgets, and periodic schedule units must remain consistent with firmware expectations. Misconfigured flags can produce overly aggressive passive scans, missed matches, excessive off-channel time, or aborts that race with completion.

## Test and Build Signals

Build signals include successful compilation of all scan command builders against the selected firmware API versions. Runtime validation should cover single-shot active and passive scans, scheduled scans, aborts, per-channel iteration notifications, profile match reporting, 6 GHz/UHB scan flags, adaptive dwell, channel survey notifications, and boundary cases at maximum channel, SSID, short SSID, and BSSID counts.
