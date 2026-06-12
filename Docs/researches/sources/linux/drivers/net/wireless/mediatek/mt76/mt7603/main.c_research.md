# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/main.c

## Purpose
This file defines the MT7603 mac80211 operations and module entry points. It handles radio start/stop, interface add/remove, channel configuration, filters, BSS changes, station lifecycle hooks, power-save buffering, keys, EDCA, AMPDU actions, rate table updates, TX entry, SAR, and driver registration with platform/PCI buses.

## Important APIs/Data Structures
- `mt7603_ops` is the `struct ieee80211_ops` table exported to mac80211.
- `mt7603_start()` and `mt7603_stop()` control running state and periodic MAC work.
- `mt7603_add_interface()` and `mt7603_remove_interface()` allocate interface indexes, MAC/BSSID registers, and per-vif WCIDs.
- `mt7603_set_channel()`, `mt7603_config()`, and `mt7603_set_sar_specs()` coordinate channel/power changes.
- `mt7603_sta_add()`, `mt7603_sta_event()`, `mt7603_sta_remove()`, and `mt7603_sta_ps()` implement chip-specific station handling.
- `mt7603_set_key()`, `mt7603_conf_tx()`, `mt7603_ampdu_action()`, and `mt7603_tx()` bridge mac80211 requests to MAC helpers.

## Control Flow
mac80211 starts the device through `mt7603_start()`, which starts MAC hardware and schedules watchdog/stat work. Interface creation reserves a vif index and WTBL entry, while station creation allocates a station WTBL slot. Config changes call common channel update, which reaches `mt7603_set_channel()` to stop beacons/MAC, ask MCU to switch channel, update RSSI offsets/timing, restart MAC, reset stats, and restore beacon timers. Module init registers the SoC WMAC platform driver first and then the PCI driver when enabled.

## Dependencies
This file depends on mac80211 station/interface/key/AMPDU APIs, PCI/platform driver declarations from other mt7603 files, common mt76 helpers, EEPROM offsets, MAC helper functions, module infrastructure, and regulatory/SAR APIs.

## Integration Points
`init.c` registers the hardware using this ops table. `mac.c` implements most hardware operations called here. `beacon.c` handles beacon timer changes. `mcu.c` performs channel/power commands. Common mt76 functions provide station state, TX queue wake, scan, survey, antenna, and TIM helpers.

## Risks
Interface and WCID indexes are limited and manually mapped near reserved WTBL entries. Power-save buffering and release manipulate per-station SKB queues under `ps_lock`. Channel switching disables tasklets/beacons and must restart them correctly. Unsupported ciphers intentionally fall back to software encryption.

## Test/Build Signals
Runtime signals include successful module load/unload, interface creation in STA/AP modes, association, encrypted traffic, AMPDU operation, beacon enable/disable, channel switches, SAR power updates, queue parameter changes, and platform plus PCI registration behavior.
