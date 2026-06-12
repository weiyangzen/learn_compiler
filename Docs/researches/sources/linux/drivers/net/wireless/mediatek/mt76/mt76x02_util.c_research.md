# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_util.c

## Purpose
Shared mac80211 utility layer for mt76x02 devices. It defines supported rates/interface combinations, initializes common hw/wiphy state, manages VIF/STA/WCID setup, filters, AMPDU, keys, EDCA, coverage/RTS, scanning, power-save, BSS changes, LEDs, and address lists.

## Important APIs/Data Structures
Important APIs include `mt76x02_init_device`, `mt76x02_configure_filter`, `mt76x02_sta_add/remove`, `mt76x02_add/remove_interface`, `mt76x02_ampdu_action`, `mt76x02_set_key`, `mt76x02_conf_tx`, `mt76x02_set_coverage_class`, `mt76x02_set_rts_threshold`, `mt76x02_sta_rate_tbl_update`, `mt76x02_sw_scan_complete`, `mt76x02_sta_ps`, `mt76x02_bss_info_changed`, and `mt76x02_config_mac_addr_list`.

## Control Flow
Device init configures work, queue/rate limits, interface combinations, DFS/LED support for MMIO, USB headroom/limits for USB, hw flags, global WCID, slot time, and chainmask. Interface add selects a BSS index, programs group WCID, and tracks masks. Key setup validates cipher/mode limitations, configures WCID/shared keys, and selects software fallbacks. BSS changes update BSSID, protection, beacon interval/enabled state, preamble, and slot timing.

## Dependencies
Depends on mac80211 operation contracts, mt76 WCID/queue helpers, shared MAC/beacon/DFS/LED/register helpers, and kernel LED/debug configuration.

## Integration Points
Referenced by both USB and PCI operations tables and mt76 driver ops. It is the common behavioral layer exposed to mac80211 above chip-specific bus/PHY code.

## Risks
Key offload limitations are security-sensitive; unsupported GTK cases must correctly fall back to software. VIF index allocation constraints can reject valid-looking configurations. USB and MMIO interface limits differ, and BSS index shifting for station mode is subtle.

## Test/Build Signals
Build requires mac80211 APIs, optional mesh/LED config paths, and shared helper exports. Runtime signals include successful VIF/STA creation, encrypted traffic, AMPDU setup, AP beaconing, scan recovery, and correct address list exposure.
