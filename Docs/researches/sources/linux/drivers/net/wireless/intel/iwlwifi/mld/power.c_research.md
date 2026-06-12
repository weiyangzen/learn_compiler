# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/power.c

## Purpose
This file builds and sends MLD power-management commands: device power save, beacon filtering, per-MAC power tables, U-APSD, DTIM skipping, 6 GHz AP power constraints, and per-link TX power restrictions.

## Important APIs/Data Structures
- `iwl_mld_update_device_power()` sends `POWER_TABLE_CMD` with global power-save and D3 flags.
- `iwl_mld_enable_beacon_filter()` and `iwl_mld_disable_beacon_filter()` control firmware beacon filtering for station interfaces.
- `iwl_mld_update_mac_power()` builds `struct iwl_mac_power_cmd` for a VIF and sends `MAC_PM_POWER_TABLE`.
- `iwl_mld_send_ap_tx_power_constraint_cmd()` sends 6 GHz AP/TPE power constraints.
- `iwl_mld_set_tx_power()` sends per-link `REDUCE_TX_POWER_CMD`.

## Control Flow
Device power-save is enabled unless the module power scheme is CAM or a station VIF disabled PS. MAC power command construction selects a representative active link for MLD station VIFs, computes keepalive from beacon/DTIM, enables PS only when VIF PS is enabled and TDLS is absent, selects D3/low-latency/default timeouts, and appends U-APSD or PS-poll settings. Beacon filter commands are station-only and optionally include CQM RSSI thresholds and D3 abort timing.

## Dependencies
The file depends on mac80211 VIF/link configuration, MLD private VIF/link data, TDLS station counts, firmware command helpers, power constants, debugfs knobs, and firmware command-version lookup.

## Integration Points
Association, suspend/D3, link changes, debugfs power settings, and regulatory/TPE updates call these helpers. The 6 GHz constraint command integrates mac80211 TPE data with firmware PHY operations.

## Risks
For MLD VIFs, firmware receives one MAC power config, so the implementation picks the lowest active link; divergent per-link DTIM/beacon settings may be compressed. U-APSD AC/TID mapping must remain aligned with firmware expectations. TX power command length changes with firmware command version 10 vs 11.

## Test/Build Signals
`BUILD_BUG_ON()` checks align command arrays with mac80211 TPE arrays. Runtime command failures are logged for beacon filtering, AP TX constraints, and power commands.
