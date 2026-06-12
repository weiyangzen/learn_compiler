# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/mac.c

## Purpose
This file implements MT7601U MAC-layer helpers for address programming, TX/RX rate/status conversion, protection and TSF settings, statistics work, WCID/key programming, RX metadata processing, and encryption key setup.

## Important APIs/Data Structures
Important functions include `mt7601u_set_macaddr`, `mt76_mac_tx_rate_val`, `mt76_mac_wcid_set_rate`, `mt7601u_mac_fetch_tx_status`, `mt76_send_tx_status`, `mt7601u_mac_set_protection`, `mt7601u_mac_config_tsf`, `mt7601u_mac_work`, `mt7601u_mac_wcid_setup`, `mt7601u_mac_set_ampdu_factor`, `mt76_mac_process_rx`, `mt76_mac_wcid_set_key`, and `mt76_mac_shared_key_setup`. Data structures include `struct mt76_tx_status`, `struct mt7601u_rxwi`, WCID tables, and mac80211 RX/TX status blocks.

## Control Flow
TX status paths fetch FIFO status, translate hardware rates/retry/ACK fields into mac80211 status, and report with or without SKBs. RX processing validates MPDU length, maps decryption flags, computes RSSI/rate/band metadata, tracks beacon RSSI/frequency offset, and returns payload length for DMA code. MAC work periodically reads counter spans, updates AMPDU averages, checks MAC error conditions, and requeues itself. Key setup writes WCID/shared key material and cipher mode fields.

## Dependencies
Dependencies include mac80211 rate/RX/TX status APIs, MT7601U register macros, PHY RSSI helpers, tracepoints, RCU, spinlocks, and encryption cipher constants.

## Integration Points
DMA RX calls `mt76_mac_process_rx`; main mac80211 callbacks call protection, TSF, WCID, key, and rate helpers; debugfs reads statistics updated here.

## Risks
Rate conversion must match hardware encoding. RX decryption flags intentionally leave PN validation to mac80211, so incorrect flag handling can affect security. Key programming touches pairwise and shared tables and must preserve cipher mode bits.

## Test/Build Signals
Runtime signals include valid RX signal/rate reporting, accurate TX status, working hardware encryption for supported ciphers, periodic AMPDU stats, and no MAC error resets during normal operation.
