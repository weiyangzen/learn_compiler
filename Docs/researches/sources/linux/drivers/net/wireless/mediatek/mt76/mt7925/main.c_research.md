# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/main.c

## Purpose
This file defines the MT7925 mac80211 operations and most high-level driver behavior. It advertises HE/EHT/MLO capabilities, starts/stops runtime operation, manages interfaces/stations/keys, handles ROC, scanning, PM, SAR, channel contexts, AP mode, MLO link changes, CSA, rfkill polling, and exposes `mt7925_ops`.

## Important APIs and Data Structures
- Capability builders: `mt7925_init_he_caps()`, `mt7925_init_eht_caps()`, `mt7925_init_mlo_caps()`, and `mt7925_set_stream_he_eht_caps()`.
- Start path: `__mt7925_start()` sets regulatory channel domain, RTS threshold, counters, running state, watchdog work, and optional rfkill polling.
- Interface path: `mt7925_add_interface()` and `mt7925_mac_link_bss_add()` allocate BSS/link indices, reserved WCIDs, OMAC/WMM IDs, and firmware dev state.
- ROC path: `mt7925_set_roc()`, `mt7925_set_mlo_roc()`, `mt7925_abort_roc()`, and `mt7925_roc_work()`.
- Security path: `mt7925_set_key()` and `mt7925_set_link_key()` map mac80211 ciphers to connac3 firmware ciphers and send key TLVs.
- Station path: `mt7925_mac_sta_add()`, `mt7925_mac_sta_event()`, `mt7925_mac_sta_remove()`, and MLO link add/remove helpers.
- PM/scanning path: `mt7925_set_runtime_pm()`, `mt7925_scan_work()`, `mt7925_hw_scan()`, `mt7925_start_sched_scan()`, suspend/resume hooks, and MLO PM work.
- Channel path: channel context assign/change/unassign, `mt7925_csa_work()`, and channel-switch callbacks.
- `const struct ieee80211_ops mt7925_ops` is the exported operation table.

## Control Flow
After registration, mac80211 calls `start`, which enters MCU channel-domain setup and schedules the watchdog. Adding an interface allocates a BSS/link context and creates firmware dev info. Channel contexts later bind that context to a concrete channel, and BSS/STA changes drive MCU BSS and STA update commands.

Station addition allocates WCIDs, publishes them through RCU, wakes the device from PM, initializes WTBL counters, updates BSS information for station mode, and sends firmware STA records. MLO paths create per-link `mt792x_bss_conf` and `mt792x_link_sta` objects, select active links, and may run MLO ROC for EMLSR/STR setup.

Configuration changes are mostly serialized with `mt792x_mutex_acquire`. Monitor mode toggles sniffer and PM/deep-sleep policy. Scan requests are forwarded to MCU command builders; scan completion events are processed later by `mt7925_scan_work`.

## Dependencies
This file depends on mac80211/cfg80211, mt76 core operations, mt792x shared helpers, MT7925 MCU/MAC/regulatory helpers, Linux PCI/platform/module headers, IPv6 neighbor offload support when enabled, and PM/WoW support when configured.

## Integration Points
`init.c` exports this operation table through device registration. `mcu.c` supplies almost every firmware command used here. `mac.c` supplies low-level TX/RX/station callbacks. Bus drivers reuse `mt7925_ops` via mt792x bus-specific ops adaptation.

## Risks
- MLO link lifecycle is complex and mixes devm allocations, RCU pointers, deflink reuse, and firmware state. Partial failure paths must avoid leaking WCIDs or leaving stale RCU links.
- PM, monitor mode, and deep sleep interact; monitor mode disables PM/deep sleep and beacon filtering.
- Some callbacks use legacy `vif->bss_conf` while others are link-aware; incorrect link ID selection can program the wrong BSS.
- ROC grant waits time out after 4 seconds and must clear state and abort firmware ROC to avoid a stuck ROC bit.
- Channel-switch support intentionally rejects MLD and non-associated/non-station cases.

## Test and Build Signals
Build signals include successful export of `mt7925_ops` and conditional PM/testmode/IPv6 members. Runtime validation includes mac80211 phy registration, interface add/remove, STA association and teardown, key install/remove for supported ciphers, hardware scan and scheduled scan completion, AP start/stop, ROC timeout/recovery, MLO link changes, suspend/resume, SAR updates, and CSA behavior.
