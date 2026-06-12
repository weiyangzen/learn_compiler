# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/main.c

## Purpose
This file defines the MT7921 mac80211 operation table and the high-level wireless behavior for start/stop, virtual interfaces, station lifecycle, keys, channel changes, scan/ROC, AP mode, power management, antenna/SAR, monitor/sniffer mode, channel contexts, CSA, rfkill, and HE capability advertisement.

## Important APIs/data structures
The public object is `const struct ieee80211_ops mt7921_ops`. Public functions also include `mt7921_set_stream_he_caps()`, `__mt7921_start()`, `mt7921_roc_abort_sync()`, `mt7921_roc_work()`, `mt7921_set_channel()`, `mt7921_set_runtime_pm()`, `mt7921_mac_sta_add()`, `mt7921_mac_sta_event()`, `mt7921_mac_sta_remove()`, `mt7921_scan_work()`, `mt7921_set_tx_sar_pwr()`, and `mt7921_csa_work()`.

## Control flow
Startup enables the MAC in firmware, applies channel domain and RX path, pushes SAR power, resets counters, starts watchdog work, toggles PCIe radio LEDs, and optionally starts RF pin polling. Interface add allocates BSS/OMAC/WMM indices, creates the firmware device record, reserves a WTBL entry, initializes WCID state, and enables beacon filter/CQM features. Station add allocates a WCID, wakes PM, creates firmware STA state, and updates 6 GHz power type; association events finalize BSS/STA records and reset airtime counters; removal tears down STA/BSS state and clears polling. Channel, scan, ROC, AP, key, AMPDU, monitor, suspend/resume, SAR, CSA, and rfkill callbacks all acquire the mt792x mutex around firmware or shared state updates.

## Dependencies
The file depends on mac80211/cfg80211 operations, mt76 TX/RX helpers, mt792x shared helpers, `mcu.c` command functions, PM helpers, IPv6 neighbor offload support, and firmware capability bits stored in `phy->chip_cap`. HE/VHT capability setup uses standard ieee80211 capability fields and mt76 PPE helpers.

## Integration points
Bus-specific probe code passes `mt7921_ops` through `mt792x_get_mac80211_ops()`. The operations call into `mcu.c` for BSS, STA, EDCA, ROC, sniffer, beacon offload, CLC, and rfkill commands; into `mac.c` for WTBL update and reset work; and into `init.c` for capability initialization and regulatory refresh.

## Risks
Many callbacks depend on correct mutex and PM wake/sleep ordering; missing wakeups can race firmware sleep. WCID/WTBL allocation boundaries are strict, with `MT7921_MAX_AID` limiting supported AIDs. Key handling intentionally falls back to software for some ciphers and defers deletion during station reassociation, which must match security expectations. ROC and CSA use timers and wait queues, so timeout handling is important. 6 GHz regulatory power type is inferred from active VIF count and can trigger channel updates.

## Test/build signals
Validation should cover STA association, AP start/stop, key install/remove, AMPDU setup/teardown, scans and scheduled scans, remain-on-channel and join ROC, suspend/resume, monitor mode, SAR updates, antenna changes, CSA, rfkill polling, and 6 GHz regulatory behavior. Build signals include `MT7921_COMMON`, optional IPv6, testmode, and PM configurations.
