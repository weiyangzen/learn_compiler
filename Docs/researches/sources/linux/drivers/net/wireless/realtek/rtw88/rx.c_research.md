# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rx.c

## Purpose
This file implements common rtw88 RX descriptor decoding, mac80211 RX status construction, RX byte/counter accounting, PHY-statistic updates, station RSSI EWMA updates, and scan-frequency correction from beacon/probe-response IEs.

## Important APIs/Data Structures
- `rtw_rx_stats()` accounts unicast RX bytes/counts globally and per vif.
- `rtw_rx_query_rx_desc()` decodes `struct rtw_rx_desc` into `struct rtw_rx_pkt_stat` and `struct ieee80211_rx_status`.
- `rtw_update_rx_freq_from_ie()` derives channel/frequency from management IEs during scanning.
- Internal helpers update `struct rtw_dm_info`, `struct rtw_pkt_count`, `struct rtw_sta_info`, EVM/SNR/RSSI EWMA values, and mac80211 status fields.

## Control Flow
The HCI RX path passes a raw descriptor to `rtw_rx_query_rx_desc()`. It clears packet stats, extracts packet length, CRC/ICV state, driver-info size, encryption state, MAC ID, C2H flag, PPDU count, rate, bandwidth, and TSF. C2H packets return early. Data packets locate PHY status and 802.11 header, call chip-specific `query_phy_status` when present, then fill mac80211 RX status. Address matching iterates active vifs atomically, filters by BSSID and destination/beacon, updates PHY counters, locates a station by transmitter, and updates station RSSI.

## Dependencies
The file depends on `main.h`, `rx.h`, power-save/debug/firmware helpers, mac80211 frame helpers, cfg80211 IE channel parsing, chip `rx_pkt_desc_sz`, chip `query_phy_status`, and descriptor rate constants from the rtw88 core.

## Integration Points
USB and SDIO RX handlers both call `rtw_rx_query_rx_desc()` and then pass non-C2H frames to mac80211. Firmware C2H paths rely on the `is_c2h` early return. Dynamic-management code consumes the packet counters and RSSI/EVM/SNR state updated here.

## Risks
Descriptor offset math is central: `desc_sz + shift + drv_info_sz` must match transport buffer layout or headers are misparsed. Bad rate values are sanitized, but invalid packet lengths are mostly left to transport-level checks. Frequency correction depends on scan state and beacon/probe IE validity. Atomic vif iteration limits what can safely be done inside callbacks.

## Test/Build Signals
Signals include successful RX on USB/SDIO transports, correct C2H dispatch, sane RSSI/signal/rate/bandwidth in monitor or station mode, scan results on 2.4 GHz with scan offload/channel-invalid packets, and no malformed descriptor warnings under traffic.
