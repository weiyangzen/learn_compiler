# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/stats.h

## Purpose

`stats.h` defines legacy and newer firmware statistics command and notification ABIs. It covers per-RX, per-TX, general radio, load, Bluetooth coexistence, operational, PHY, MAC, duration, and HE statistics. The header is used by diagnostic, telemetry, rate-control, beacon monitoring, and debug paths that consume firmware counters.

## Important APIs and Data Structures

- Legacy statistics notifications are represented by `iwl_notif_statistics_v10`, `iwl_notif_statistics_v11`, and `iwl_notif_statistics`, composed from RX, TX, general, and load substructures.
- RX structures include `mvm_statistics_rx_non_phy*`, `mvm_statistics_rx_phy*`, `mvm_statistics_rx_ht_phy*`, `mvm_statistics_rx*`, and per-notification `iwl_statistics_rx_ntfy`.
- TX structures include `mvm_statistics_tx_non_phy*`, `mvm_statistics_tx_non_phy_agg`, `mvm_statistics_tx_channel_width`, `mvm_statistics_tx*`, and `iwl_statistics_tx_ntfy`.
- General/load structures include `mvm_statistics_dbg`, `mvm_statistics_div`, `mvm_statistics_bt_activity`, `mvm_statistics_general_common*`, `mvm_statistics_general*`, and `mvm_statistics_load*`.
- `iwl_statistics_cmd` and `iwl_statistics_cmd_flags` request legacy statistics behavior such as clear-after-report or disabling unsolicited notifications.
- Newer system statistics use `iwl_system_statistics_cmd`, `iwl_statistics_notify_type_id`, `iwl_statistics_cfg_flags`, `iwl_fw_statistics_type`, `iwl_statistics_ntfy_hdr`, and typed payloads including `iwl_system_statistics_notif_oper`, `iwl_system_statistics_part1_notif_oper`, `iwl_system_statistics_end_notif`, `iwl_statistics_operational_ntfy`, `iwl_statistics_phy_ntfy`, `iwl_statistics_mac_ntfy`, `iwl_statistics_duration_ntfy`, and `iwl_statistics_he_ntfy`.

## Control Flow

For legacy statistics, firmware may send periodic notifications after beacons unless disabled by `iwl_statistics_cmd`. The host can request clearing behavior with `IWL_STATISTICS_FLG_CLEAR`. For newer system statistics, the host sends `iwl_system_statistics_cmd` with a configuration mask, periodic interval, and type mask. Firmware then emits one or more typed notifications with `iwl_statistics_ntfy_hdr` plus payload, optionally ending a multipart sequence with `iwl_system_statistics_end_notif`.

## Dependencies

The file includes `mac.h` and `mac-cfg.h` for MAC index, link count, and station count constants such as `NUM_MAC_INDEX`, `MAC_INDEX_AUX`, `NUM_MAC_INDEX_CDB`, `IWL_FW_MAX_LINKS`, and `IWL_STATION_COUNT_MAX`. It also relies on kernel endian types and `BIT()`.

## Integration Points

Statistics integrate with debugfs/telemetry reporting, beacon health tracking, rate-control inputs, channel-load/survey consumers, Bluetooth coexistence diagnostics, firmware debugging, and multi-link operational accounting. Per-link, per-MAC, per-PHY, and per-STA arrays are join points with MAC/link configuration and station table management.

## Risks

The header contains many versioned payloads and array sizes derived from other API headers. A mismatch between notification type, version, size, and parser structure can corrupt counter interpretation. Some fields are documented as unknown, so consumers must avoid treating every counter as stable policy input. Reset/clear flags can also affect later diagnostics if used unintentionally.

## Test and Build Signals

Build validation should catch missing constants from `mac.h`/`mac-cfg.h` and structure-size assumptions in consumers. Runtime validation should verify legacy periodic statistics, on-demand statistics, clear/no-clear behavior, typed system statistics, multipart end notifications, and sane counter updates for RX, TX, beacon, channel-load, BT coexistence, and HE activity.
