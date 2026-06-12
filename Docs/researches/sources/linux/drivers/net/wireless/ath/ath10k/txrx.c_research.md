# Research: sources/linux/drivers/net/wireless/ath/ath10k/txrx.c

## Purpose
Implements common ath10k TX completion cleanup and peer map maintenance shared by HTT/mac paths.

## Important APIs/Data Structures
Public functions are `ath10k_txrx_tx_unref()`, `ath10k_peer_find()`, `ath10k_peer_find_by_id()`, `ath10k_wait_for_peer_created()`, `ath10k_wait_for_peer_deleted()`, `ath10k_peer_map_event()`, and `ath10k_peer_unmap_event()`. It manipulates `htt->pending_tx` IDR, `struct ath10k_peer`, `ar->peer_map`, peer ID bitmaps, `ath10k_txq`, skb control blocks, and mac80211 `ieee80211_tx_status`.

## Control Flow
TX unref validates the MSDU ID, removes the skb from pending TX under `htt->tx_lock`, updates queued counters and airtime, unmaps DMA for non-HL buses, completes off-channel waits if applicable, derives mac80211 ACK/NOACK status from HTT completion state, records ACK RSSI when available, and reports extended TX status. Peer map events create or update peer records under `data_lock`; unmap events clear IDs and free the peer once no IDs remain.

## Dependencies
Depends on ath10k core, HTT, mac layer helpers, debug/trace, mac80211 TX status APIs, IDR, RCU, spinlocks, wait queues, and DMA mapping.

## Integration Points
HTT completion/event handlers call these functions. mac80211 receives final TX status and peer availability waiters synchronize vdev/peer lifecycle with firmware mapping events.

## Risks
Invalid or duplicate firmware MSDU IDs can leak or double-complete TX state if not rejected. Off-channel completion is guarded by skb identity to avoid completing stale waits. Peer map/unmap must keep `peer_map` and peer bitmaps consistent across multiple IDs.

## Test/Build Signals
Runtime signals include clean TX completion accounting, no invalid MSDU/peer warnings, correct ACK status in mac80211, successful peer-created/deleted waits, and trace `ath10k_txrx_tx_unref` events.
