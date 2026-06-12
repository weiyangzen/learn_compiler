# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.c

## Purpose
This file implements Wi-Fi 7 monitor-mode datapath parsing for RX and TX status rings. It decodes HAL TLVs, builds PPDU/radiotap metadata, reconstructs monitor MPDUs/MSDUs, updates peer monitor stats, and delivers monitor frames to mac80211.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_mon_process_ring()` is the public monitor ring processing entry point.
- `ath12k_wifi7_dp_mon_tx_parse_mon_status()` parses TX monitor status for a PPDU.
- `ath12k_wifi7_dp_mon_rx_parse_status_tlv()` is the central RX status TLV decoder.
- `ath12k_wifi7_dp_mon_srng_process()` processes RXDMA1 monitor destination rings.
- `ath12k_wifi7_dp_rx_reap_mon_status_ring()` handles monitor status buffer reaping and replenishment.
- Main data structures include `struct ath12k_mon_data`, `struct hal_rx_mon_ppdu_info`, `struct dp_mon_mpdu`, `struct dp_mon_tx_ppdu_info`, and monitor buffer IDR rings.

## Control Flow
For RX monitor status, buffers are reaped from the status ring, DMA-synced/unmapped, validated for `HAL_RX_STATUS_BUFFER_DONE`, queued for parsing, and replaced with fresh buffers. TLV parsing accumulates PPDU start/end data, user stats, RSSI, HT/VHT/HE/EHT signal fields, MPDU/MSDU delimiters, and EHT aggregated TLVs. Completed monitor MPDUs are delivered with radiotap metadata.

For RXDMA1 monitor destination mode, destination descriptors provide buffer ids and end offsets; buffers are queued until PPDU completion, parsed, peer stats are updated, and buffers are freed. TX monitor parsing creates per-PPDU protocol/data records, decodes FES, response-required, ACK/RTS/CTS/protection frames, and emits monitor frames through the same delivery path.

## Dependencies
The file depends heavily on Wi-Fi 7 HAL descriptor definitions, common monitor helpers in `../dp_mon.h`, peer lookup, RX descriptor helpers, debug logging, NAPI skb delivery, DMA mapping APIs, IDR buffer tracking, and mac80211 radiotap status conventions.

## Integration Points
`dp.c` calls `ath12k_wifi7_dp_mon_process_ring()` for RX monitor status, RX monitor destination, and TX monitor destination ring masks. RX/TX monitor output integrates with common `ath12k_dp_mon_*` helpers for merging MSDUs, radiotap updates, peer stats, and delivery to mac80211.

## Risks
The parser is TLV-order sensitive and carries PPDU continuation state across NAPI schedules, so missed end markers can leak or corrupt accumulated state. Buffer IDR lookup failures and missing DMA done markers can drop monitor buffers. EHT TLV aggregation is bounded by `HAL_RX_MON_MAX_AGGR_SIZE`; overflow silently stops appending. Several TODOs remain for precise MU RSSI, MSDU start parsing, and user count details. Monitor destination processing must carefully replenish buffers to avoid ring starvation.

## Test and Build Signals
Exercise monitor mode with RX and TX traffic across legacy, HT, VHT, HE, and EHT rates. Validate radiotap fields, PPDU done accounting, peer SU/MU stats updates, FCS-error reporting, TX protection frame generation, and recovery from invalid buffer ids or missing DMA done markers. Build signals include compatibility with HAL TLV struct layouts and common monitor helper signatures.
