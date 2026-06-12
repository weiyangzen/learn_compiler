# Research: sources/linux/drivers/net/wireless/mediatek/mt76/tx.c

## Purpose
This file implements shared mt76 transmit scheduling, mac80211 TXQ draining, pending/offchannel queues, power-save frame release, TX status tracking, queue completion, and TX/RX token allocation.

## Important APIs/Data Structures
Exports include `mt76_tx`, `mt76_txq_schedule`, `mt76_txq_schedule_all`, `mt76_tx_worker_run`, `mt76_release_buffered_frames`, `mt76_tx_status_*`, `__mt76_tx_complete_skb`, `mt76_queue_tx_complete`, `mt76_token_consume`, `mt76_token_release`, `mt76_rx_token_consume`, and `mt76_rx_token_release`. It uses `struct mt76_wcid`, `struct mt76_txq`, `struct mt76_queue`, IDRs for packet IDs/tokens, and mac80211 TXQ APIs.

## Control Flow
mac80211 TX either queues frames onto WCID pending/offchannel lists or drains scheduled TXQs. The worker services pending WCID lists, then per-AC TXQ lists, batching frames until queues stop, reset/offchannel state appears, or non-AQL limits are hit. Completion marks DMA and TX-status events, eventually passing status to mac80211. Token helpers allocate descriptor tokens and block/unblock TX when capacity thresholds are crossed.

## Dependencies
Dependencies include mac80211 TXQ/status APIs, mt76 driver queue ops, RCU WCID lookup, spinlocks, IDR allocation, WED token accounting, and optional testmode integration.

## Integration Points
All mt76 bus backends feed into this scheduler through `queue_ops->tx_queue_skb`, `kick`, and completion callbacks. It also integrates with WED, power-save buffering, offchannel management, and testmode TX.

## Risks
Queue and token counters are shared across IRQ/worker contexts and must remain balanced. Status handling depends on both DMA_DONE and TXS_DONE events, with timeout cleanup for stale packet IDs. Incorrect non-AQL throttling can starve stations or overfill firmware queues.

## Test/Build Signals
Runtime signals include active data traffic, stable TXQ scheduling, no stuck `tx_wait`, accurate mac80211 TX status, successful PS frame release, and token count returning below block thresholds.
