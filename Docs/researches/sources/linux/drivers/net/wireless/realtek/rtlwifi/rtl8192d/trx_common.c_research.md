# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.c

## Purpose
This file implements common RTL8192D RX descriptor parsing, PHY status translation, RSSI/link-quality smoothing, and generic descriptor get/set helpers for TX/RX rings.

## Important APIs/Data Structures
Exports include `rtl92d_rx_query_desc`, `rtl92d_set_desc`, and `rtl92d_get_desc`. Static helpers decode CCK/OFDM PHY status, translate signal strength to dBm, update UI RSSI/link quality windows, smooth per-path RSSI/EVM, and classify packets by BSSID/self/beacon. It uses `struct rtl_stats`, `struct ieee80211_rx_status`, `struct rx_fwinfo_92d`, `struct phy_sts_cck_8192d`, and descriptor accessors from `trx_common.h`.

## Control Flow
RX flow starts in `rtl92d_rx_query_desc`: descriptor fields populate `rtl_stats` and mac80211 RX status, failed CRC/decrypt/HT/bandwidth flags are set, and PHY status is parsed when present. PHY parsing branches on CCK versus OFDM/MCS rates, computes per-path power/RSSI/EVM, updates packet quality for matching BSSID frames, and smooths values for UI and DM consumers. Descriptor get/set flow switches on TX/RX and descriptor name, writes ownership/buffer/length/EOR fields with write memory barriers before ownership handoff.

## Dependencies
It depends on rtlwifi base/stat helpers, RTL8192D definitions, and `trx_common.h` bitfield accessors. It uses mac80211 frame-control helpers, `ether_addr_equal`, SKB data layout, and rate mapping via `rtlwifi_rate_mapping`.

## Integration Points
The PCI TRX path calls these common functions through driver operations while handling DMA rings. Dynamic-management code consumes smoothed RSSI/PWDB values updated here. mac80211 receives the filled `ieee80211_rx_status`.

## Risks
Descriptor offsets and SKB pointer arithmetic must match hardware DMA layout. CCK and OFDM PHY status formulas are hardware-specific and can skew RSSI or link quality. `rx_status->signal` is adjusted from receive signal power; bad calibration affects user-visible signal. Ownership writes require barriers to avoid DMA races.

## Test/Build Signals
Build validates descriptor accessors and mac80211 field names. Runtime signals include correct RX packet length/rate/bandwidth/decrypt flags, stable RSSI/link quality, no DMA ring stalls, and successful packet reception under CCK, OFDM, HT, AMPDU, encrypted, and error cases.
