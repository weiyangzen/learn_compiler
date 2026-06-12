# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/stats.c

## Purpose
`stats.c` requests firmware statistics, converts selected firmware statistics into mac80211 station information, updates link signal/channel-load state, and derives scan traffic load from periodic operational statistics.

## Important APIs/Data Structures
Public APIs are `iwl_mld_request_periodic_fw_stats()`, `iwl_mld_clear_stats_in_fw()`, `iwl_mld_mac80211_sta_statistics()`, `iwl_mld_handle_stats_oper_notif()`, and `iwl_mld_handle_stats_oper_part1_notif()`. `struct iwl_mld_stats_data` carries notification-wait state for on-demand station stats. Internal helpers translate `rate_n_flags` to `struct rate_info`, update `iwl_mld_link_sta::signal_avg`, and recalculate `mld->scan.traffic_load`.

## Control Flow
On-demand station statistics register a wait for operational, part1, and end notifications, send `SYSTEM_STATISTICS_CMD` with reset/on-demand masks, fill signal average for the target firmware station, wait up to 500 ms, and remove the matching notification handlers so incomplete on-demand data is not processed globally. Periodic stats requests enable or disable firmware reporting every five seconds. Operational notifications process per-link airtime and beacon energy, per-station average energy, and per-phy channel load.

## Dependencies
The file depends on `mld.h`, `stats.h`, `sta.h`, `mlo.h`, `hcmd.h`, `iface.h`, `scan.h`, `phy.h`, firmware stats APIs, mac80211 station/rate structures, notification waits, RCU/wiphy dereferencing, and EMLSR helpers.

## Integration Points
It feeds scan policy through `mld->scan.traffic_load`, feeds link selection/EMLSR through RSSI and channel-load updates, serves mac80211 `drv_sta_statistics`, and updates per-link station state consumed by station info and TLC reporting.

## Risks
The mac80211 station-stat API explicitly returns no data while multiple active links are present, so EMLSR/MLO users may see incomplete station info. Firmware zero energy values are treated as missing. On-demand stats and periodic stats share firmware state, so handler deletion and reset timing are important to avoid processing partial windows.

## Test/Build Signals
No listed KUnit suite directly targets stats. Build signals are firmware stats structure sizes, `BUILD_BUG_ON()` array assumptions, and successful compilation of rate conversion. Runtime signals include periodic stats notifications, CQM RSSI events, internal MLO scan triggers on low RSSI, and channel load updates.
