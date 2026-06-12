# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac_mac.c

## Purpose
`mt76_connac_mac.c` implements shared Connac MAC helpers for PPE thresholds, runtime PM, pending TX during sleep, TXP construction/unmapping, TX queue setup, TXWI construction, TX status processing, HE radiotap decoding, RX header translation repair, RX rate parsing, aggregation checks, and token cleanup.

## Important APIs/Data Structures
- PM helpers: `mt76_connac_pm_wake()`, `mt76_connac_power_save_sched()`, `mt76_connac_pm_queue_skb()`, `mt76_connac_pm_dequeue_skbs()`, and `mt76_connac_free_pending_tx_skbs()`.
- TXP helpers: `mt76_connac_write_hw_txp()`, `mt76_connac_txp_skb_unmap()`, `mt76_connac_tx_complete_skb()`, and `mt76_connac_init_tx_queues()`.
- TX descriptor helpers: `mt76_connac2_mac_tx_rate_val()` and `mt76_connac2_mac_write_txwi()`.
- TX status helpers: `mt76_connac2_mac_fill_txs()` and `mt76_connac2_mac_add_txs_skb()`.
- RX helpers: `mt76_connac2_mac_decode_he_radiotap()`, `mt76_connac2_reverse_frag0_hdr_trans()`, and `mt76_connac2_mac_fill_rx_rate()`.
- TX completion/token helpers: `mt76_connac2_tx_check_aggr()`, `mt76_connac2_txwi_free()`, and `mt76_connac2_tx_token_put()`.

## Control Flow
Runtime PM wake cancels pending power-save work and, for non-USB devices, waits up to three seconds for `MT76_STATE_PM` to clear after queueing wake work. Power-save scheduling queues delayed sleep work when PM is enabled, the device is not suspended, and the phy is awake. Pending TX skbs are stored per AC while asleep and requeued after wake.

TXWI construction chooses packet format and LMAC queue from beacon/discovery/PSD/data state, fills common TXD words with WCID, MAC, TID, status pid, protection/no-ack, and A-MSDU flags, then delegates to 802.3 or 802.11-specific descriptor filling. Fixed-rate frames compute a hardware rate and disable BA/A-MSDU as required.

TX status parsing updates byte, retry, fail, mode, MCS, NSS, bandwidth, and last-rate state from TXS records. Packet-id status records mark ACK success/failure and complete the original skb. RX helpers decode HE radiotap, reverse hardware 802.3 header translation for mesh frag0 frames, and fill mac80211 RX rate state from RX vectors.

Token cleanup unmaps TXP DMA buffers, resolves WCID/station, checks whether aggregation should start, completes skbs, returns TXWI caches, destroys the token idr, and clears management TX pending counters.

## Dependencies
- Includes `mt76_connac.h`, `mt76_connac2_mac.h`, and `dma.h`.
- Depends on mac80211 TX/RX status APIs, skb manipulation, DMA unmap APIs, mt76 token/status helpers, and WED state checks.
- Uses chip predicates from `mt76_connac.h` to select generation-specific behavior.

## Integration Points
- MT7615 MMIO uses `mt76_connac_tx_complete_skb()` and `mt76_connac_write_hw_txp()`.
- MT7615/MT7663 PM paths rely on `mt76_connac_pm_wake()` and scheduling helpers through `mt7615_mutex_acquire()`/`release()`.
- Connac2/MT792x/MT7915 drivers share TXWI, TX status, RX rate, and radiotap helpers.
- Token cleanup integrates with mt76 DMA queues and mac80211 TX completion.

## Risks
- PM wake timeout wakes mac80211 queues and returns `-ETIMEDOUT`; callers that ignore the return may send while firmware ownership is unclear.
- TXP unmap must match firmware versus hardware TXP format and the correct DMA device; wrong chip predicate can leak or double-unmap DMA mappings.
- TXWI construction has many format-specific branches; incorrect `changed`, `qid`, `vif`, or bus-type assumptions can misroute frames.
- RX radiotap helpers push data onto skb headroom and assume RX status fields are preinitialized.
- Header reverse translation for mesh relies on RXD group presence and status WCID; invalid firmware data can produce malformed frames if not checked by caller.

## Test/Build Signals
- Traffic tests should cover PM sleep/wake, queued TX during sleep, beacon, multicast, injected frames, 802.3 encap, management frames, and A-MSDU.
- TX status should update ACK, retry, fail, rate, NSS, MCS, and bandwidth counters accurately.
- Monitor captures should validate HE radiotap fields, and mesh tests should validate reverse header translation.
- Driver unload/reset should leave no token idr entries or pending management TX counters.
