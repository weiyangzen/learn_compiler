# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/main.c

## Purpose
This file is the mac80211 operations implementation for mt7615-family devices. It handles interface lifecycle, start/stop, channel changes, key installation, filter configuration, BSS changes, station lifecycle, TX submission, AMPDU setup, TSF operations, antenna selection, scanning, remain-on-channel, decapsulation offload, suspend/resume, wakeup, and GTK rekey data.

## Important APIs/Data Structures
The exported operation table is `const struct ieee80211_ops mt7615_ops`. Public helper functions include `mt7615_set_channel()`, `mt7615_mac_sta_add()`, `mt7615_mac_sta_remove()`, `mt7615_tx_worker()`, `mt7615_roc_work()`, `mt7615_roc_timer()`, and `mt7615_scan_work()`.

Key static callbacks include `mt7615_start()`, `mt7615_stop()`, `mt7615_add_interface()`, `mt7615_remove_interface()`, `mt7615_set_key()`, `mt7615_config()`, `mt7615_conf_tx()`, `mt7615_configure_filter()`, `mt7615_bss_info_changed()`, `mt7615_tx()`, `mt7615_ampdu_action()`, scan/sched-scan callbacks, remain-on-channel callbacks, and PM callbacks under `CONFIG_PM`.

## Control Flow
Start waits for MCU readiness, wakes/enables the primary and optional secondary MACs, applies channel-domain/rate-power firmware data under offload firmware, programs RX path channel info, marks the PHY running, schedules MAC work, and resets counters when this is the first running PHY. Stop cancels MAC/ROC/PM/scan work, frees pending PM TX SKBs, disables the stopped PHY's MAC/PM state, and disables the primary MAC when no PHY remains running.

Interface add allocates a vif index and OMAC index, assigns band and WMM set, reserves a WTBL entry for vif/broadcast state, initializes the WCID, updates DBDC firmware mapping, and sends device-info setup to firmware. Remove tears down BSS/station firmware state, frees pending TX, removes device-info, clears masks/WCID pointers, and cleans poll state.

Channel changes wake the device, optionally apply RX DCOC and TX DPD calibration from EEPROM, send channel info to firmware, update MAC timing, initialize DFS radar detection, reset CCA/counters, enable SKU power limits, record channel frequency, reschedule MAC work, and return to PM scheduling.

TX either submits directly through mt76 when a PM reference is available or queues the skb in Connac PM state for later wake. AMPDU actions synchronize mac80211 aggregation state with mt76 RX aggregation and firmware BA records.

## Dependencies
The file depends on Linux module/etherdevice APIs, mac80211/cfg80211 callback contracts, local `mt7615.h` and `mcu.h`, mt76 station-state/TX/PM helpers, firmware offload helpers, DFS/MAC helpers from `mac.c`, and MCU command helpers from `mcu.c`.

## Integration Points
`mt7615_ops` is passed to mt76/mac80211 during device and secondary PHY allocation. The callbacks coordinate with `init.c` wiphy setup, `mac.c` WTBL/TX/RX/DFS helpers, `mcu.c` firmware commands, `eeprom.c` calibration flags, and `dma.c` TX queues. The station add/remove functions are exported for mt76 station-state integration.

## Risks
Interface and OMAC masks are shared across primary and secondary PHYs; incorrect allocation/freeing can leak slots or collide BSS IDs. Some error paths after station or interface partial setup return early and depend on higher-level cleanup. PM-aware TX must avoid touching hardware while asleep and must normalize special queue mappings before PM queuing. Firmware-offload-disabled mode removes several callbacks, so code must handle software scan/ROC fallback paths. Key handling deliberately rejects unsupported per-STA GTK cases for adhoc/mesh.

## Test/Build Signals
Build signals include a complete `ieee80211_ops` table and resolved exported helper symbols. Runtime signals include successful `iw` interface add/remove, AP/STA mode transitions, channel changes with DFS handling, key install/removal, TX/RX traffic through PM transitions, AMPDU negotiation, scan and scheduled-scan completion events, ROC grant/expiry, suspend/resume, and correct cleanup on stop/remove.
