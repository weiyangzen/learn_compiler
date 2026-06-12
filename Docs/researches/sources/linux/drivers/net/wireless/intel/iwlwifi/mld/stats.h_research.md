# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/stats.h

## Purpose
`stats.h` exposes the MLD statistics interface to op-mode callback code and firmware notification dispatch. It is a compact declaration header for periodic statistics, on-demand mac80211 station statistics, notification handlers, and firmware stats clearing.

## Important APIs/Data Structures
The declared APIs are `iwl_mld_request_periodic_fw_stats()`, `iwl_mld_mac80211_sta_statistics()`, `iwl_mld_handle_stats_oper_notif()`, `iwl_mld_handle_stats_oper_part1_notif()`, and `iwl_mld_clear_stats_in_fw()`. No data structures are defined in this header.

## Control Flow
Consumers call the periodic request function when enabling or disabling firmware stats reporting. mac80211 station-stat callbacks call `iwl_mld_mac80211_sta_statistics()`. Firmware RX dispatch routes operational stats notifications to the two handlers, while reset/startup paths can call `iwl_mld_clear_stats_in_fw()`.

## Dependencies
The declarations require `struct iwl_mld`, `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct station_info`, and `struct iwl_rx_packet` from surrounding MLD/mac80211 headers.

## Integration Points
The implementation integrates with scan traffic-load decisions, CQM notifications, EMLSR link state, and mac80211 station information. This header is the stable include point for those features.

## Risks
Because the header exposes broad callbacks without documenting lock requirements, callers must follow the implementation's expectations around wiphy/RCU contexts and firmware-running state. Future stats-part1 implementation changes may expand behavior behind an already-declared API.

## Test/Build Signals
Build coverage confirms that all consumers see consistent prototypes. There are no direct KUnit tests for this header in the listed files.
