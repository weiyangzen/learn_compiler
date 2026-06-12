# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/main.c

## Purpose
This file implements MT7601U mac80211 operation callbacks: start/stop, interface management, channel config, RX filtering, BSS changes, station/WCID management, scanning hooks, key setup, RTS threshold, AMPDU actions, and rate table updates.

## Important APIs/Data Structures
The main export is `const struct ieee80211_ops mt7601u_ops`. Internal callbacks include `mt7601u_start`, `mt7601u_stop`, `mt7601u_add_interface`, `mt7601u_remove_interface`, `mt7601u_config`, `mt76_configure_filter`, `mt7601u_bss_info_changed`, `mt7601u_sta_add`, `mt7601u_sta_remove`, `mt7601u_set_key`, `mt76_ampdu_action`, and `mt76_sta_rate_tbl_update`. It uses `struct mt76_vif`, `struct mt76_sta`, `struct mt76_wcid`, and device WCID masks.

## Control Flow
Start enables MAC and schedules periodic MAC/calibration work; stop cancels work and stops MAC. Interface add reserves a group WCID and updates MAC address. Channel changes stop queues, retune PHY, and wake queues. BSS changes update BSSID, TSF, rates, protection, preamble, slot time, and calibration. Station add/remove allocates/frees WCIDs and programs hardware tables. Key setup maps supported ciphers to WCID/shared key hardware. AMPDU callbacks update RX aggregation bits or send BARs.

## Dependencies
Dependencies include mac80211, MT7601U MAC/PHY/TX helpers, hardware register macros, encryption cipher definitions, RCU, and device locks.

## Integration Points
`init.c` passes `mt7601u_ops` to `ieee80211_alloc_hw`. mac80211 invokes these callbacks throughout normal station-mode operation.

## Risks
The driver supports only station interface mode, but still has group WCID and shared-key handling. WCID mask handling must stay consistent across interfaces and stations. Channel changes and BSS updates are serialized by `dev->mutex` to protect hardware state.

## Test/Build Signals
Runtime signals include successful interface creation, association, channel changes, scan save/restore, hardware encryption for WEP/TKIP/CCMP, AMPDU negotiation, and stable start/stop.
