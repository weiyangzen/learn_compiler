# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_mon.c

## Purpose
`dp_mon.c` implements ath12k monitor-mode datapath helpers: monitor buffer allocation/refill, monitor destination status parsing, monitored MSDU/MPDU reconstruction, radiotap metadata construction, and monitor-derived peer RX statistics. It bridges hardware PPDU/TLV status into mac80211 monitor delivery and extended debug statistics.

## Important APIs/data structures
Key exported APIs include `ath12k_dp_rx_alloc_mon_status_buf()`, `ath12k_dp_mon_buf_replenish()`, `ath12k_dp_mon_status_bufs_replenish()`, `ath12k_dp_mon_parse_status_buf()`, `ath12k_dp_mon_rx_merg_msdus()`, `ath12k_dp_mon_update_radiotap()`, `ath12k_dp_mon_rx_deliver_msdu()`, `ath12k_dp_mon_rx_update_peer_su_stats()`, `ath12k_dp_mon_rx_update_peer_mu_stats()`, and `ath12k_dp_mon_rx_process_ulofdma()`. The file works mostly with `struct hal_rx_mon_ppdu_info`, `struct dp_mon_packet_info`, monitor `sk_buff` chains, `struct dp_rxdma_mon_ring`, `idr` buffer maps, and `struct ath12k_rx_peer_stats`.

## Control flow
Refill functions allocate aligned skb buffers, DMA-map them, store them in a ring-local `idr`, write HAL descriptors, and advance SRNG pointers. Monitor destination processing removes a buffer by cookie, unmaps DMA, sizes the skb from the DMA length, appends it to the current monitor MPDU, and replenishes one buffer. RX merge code reconstructs raw or native-wifi payloads, fills `ieee80211_rx_status`, and emits via `ieee80211_rx_napi()`. Radiotap update code prepends HE, HE-MU, EHT, or EHT-USIG TLVs when PPDU status demands them.

## Dependencies
The file depends on `dp_mon.h`, `debug.h`, `dp_tx.h`, and `peer.h`, plus HAL operations for RX descriptor payload access and SRNG helpers from the broader datapath. It uses mac80211 status/radiotap definitions and kernel skb, DMA, IDR, spinlock, and endian helpers.

## Integration points
Monitor setup in `dp_rx.c` initializes monitor queues and locks that this file later consumes. Peer statistics are updated through `ath12k_dp_link_peer` objects from `dp_peer.h`; SU stats use the matched peer directly, while MU stats find peers by AST index. RX delivery shares the same peer lookup and 802.3 fast-path policy as normal RX.

## Risks
The highest-risk areas are DMA/IDR lifetime mismatches, skb chain reconstruction, radiotap prepend sizing, and assumptions about PPDU status completeness. The native-wifi merge loop calls payload adjustment on each buffer but uses head/tail inputs, so malformed chains can produce incorrect trimming. Peer-stat updates mutate PPDU fields for legacy packets and rely on bounded MCS/NSS/GI indexes.

## Test/build signals
Build coverage should catch signature drift against HAL/mac80211 APIs. Runtime signals include monitor-mode packet capture correctness, radiotap HE/EHT fields, absence of `mon dest desc with inval buf_id` warnings, stable RX under buffer pressure, and debugfs peer RX counters matching observed traffic.
