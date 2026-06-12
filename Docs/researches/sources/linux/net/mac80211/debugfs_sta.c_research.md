# Research: sources/linux/net/mac80211/debugfs_sta.c

## Purpose
`debugfs_sta.c` creates per-station and per-link-station debugfs files. It exposes station flags, AID, buffered frames, sequence state, AMPDU aggregation controls, queue/AQL/airtime state, driver-buffered TIDs, RX counters, and decoded HT/VHT/HE/EHT capabilities.

## Important APIs/Data Structures
Main functions are `ieee80211_sta_debugfs_add()`, `ieee80211_sta_debugfs_remove()`, `ieee80211_link_sta_debugfs_add()`, `ieee80211_link_sta_debugfs_remove()`, `ieee80211_link_sta_debugfs_drv_add()`, and `ieee80211_link_sta_debugfs_drv_remove()`. Data comes from `struct sta_info`, `struct link_sta_info`, `struct ieee80211_sta_*_cap`, AMPDU MLME state, TXQ/AQL/airtime fields, and RX stats.

## Control Flow
Station add creates a directory named by MAC address under the interface `stations` directory, adds generic station files, optionally adds AQL files if the wiphy advertises AQL, and calls the driver station debugfs hook. Link-station add either creates `link-<id>` under the station for MLO or reuses the main station directory for non-MLO, then adds address/capability/counter files. Aggregation writes are wiphy-locked, parse commands such as TX start/stop and RX stop by TID, then call BA session helpers.

## Dependencies
The file depends on debugfs, `debugfs.h`, station internals from `sta_info.h`, `driver-ops.h` for driver debugfs hooks, rate/AQM/TXQ state, and WLAN capability constants. HE/EHT capability formatting uses cfg80211/mac80211 helper functions to compute PPE sizes.

## Integration Points
Interface debugfs provides the station parent directory. Driver station and link-station debugfs hooks are called after mac80211 standard files are created. BA session helpers integrate the writable `agg_status` file with live aggregation state. MLO station link changes use the driver add/remove helpers to preserve standard files while dropping driver-owned files.

## Risks
Capability dump functions are large and manually decode many bit fields, so new standard bits require careful updates and enough buffer space. Writable `agg_status`, `airtime`, and `aql` files mutate live station state. Directory-name races are acknowledged in comments: an old station directory can still exist while a new station with the same MAC is added. Link-station removal sets the parent station directory to NULL for non-MLO reuse, so call ordering matters.

## Test/Build Signals
Build with `CONFIG_MAC80211_DEBUGFS`. Runtime coverage should add/remove stations repeatedly with the same MAC, exercise non-MLO and MLO link-station directories, read HT/VHT/HE/EHT capability files, start/stop aggregation through `agg_status`, and verify driver debugfs files are removed/recreated on link changes.
