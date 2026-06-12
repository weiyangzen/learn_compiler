# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_rx.h

## Purpose
`dp_rx.h` defines RX datapath structures, constants, inline descriptor helpers, and public RX APIs for ath12k. It is the shared contract for RX buffer management, REO/TID queues, decapsulation, delivery, fragment handling, and RX pdev allocation.

## Important APIs/data structures
Core structures include `ath12k_reoq_buf`, `ath12k_dp_rx_tid`, `ath12k_dp_rx_tid_rxq`, `ath12k_dp_rx_reo_cache_flush_elem`, `dp_reo_update_rx_queue_elem`, and `ath12k_dp_rx_reo_cmd`. `enum ath12k_dp_rx_decap_type` identifies raw, native-wifi, Ethernet II, and 802.3 formats. Inline helpers wrap HAL descriptor operations for L3 padding, PPDU ID, dot11 header, crypto header, MSDU source link, and descriptor extraction.

## Control flow
Callers use allocation/setup APIs to create RX rings and pdev monitor rings, refill APIs to feed RXDMA, AMPDU APIs to set up or stop reorder queues, undecap helpers to reconstruct headers, and delivery helpers to pass skbs to mac80211. REO delete/update helpers move RX TID descriptors through inactive, cache flush, and free states.

## Dependencies
The header includes `core.h` and `debug.h`, and depends on HAL descriptor types, mac80211 RX/TID definitions, Linux skb queues and timers, and ath12k peer/pdev datapath types.

## Integration points
`dp_peer.h` embeds RX TID state from this header. `dp_rx.c` implements the APIs. Monitor delivery in `dp_mon.c` reuses descriptor extraction, peer lookup, decap-type handling, and RX status conventions.

## Risks
Several helpers dereference HAL operation pointers, so hardware version initialization must be complete before use. Duplicate-looking declarations for some helpers reflect exported non-inline implementations or ABI boundaries and should be changed carefully. TID arrays include `IEEE80211_NUM_TIDS + 1`, so callers must preserve the non-QoS slot convention.

## Test/build signals
Build should validate inline HAL operation signatures and all users of exported prototypes. Runtime signals include successful RX ring refill, reorder queue setup/cleanup, fragment reassembly timeout behavior, and correct mac80211 status fields across legacy, HT, VHT, HE, and EHT packets.
