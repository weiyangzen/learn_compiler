# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/tx.c

## Purpose
This file implements the MT7601U mac80211 TX path: queue mapping, skb padding, TXWI construction, DMA enqueue, TX completion status cleanup, TX status polling, and EDCA/WMM queue configuration.

## Important APIs/data structures
- `mt7601u_tx()` is the mac80211 transmit callback.
- `mt7601u_tx_status()` removes driver/DMA headers and reports completed skbs to mac80211.
- `mt7601u_tx_stat()` drains hardware TX status FIFO and forwards status to rate control.
- `mt7601u_conf_tx()` programs EDCA and WMM queue parameters.
- Internal helpers map mac80211 AC queues to hardware queues, encode/decode packet IDs for retry inference, and build `struct mt76_txwi`.

## Control flow
Transmit starts with queue mapping through `skb2q()`. The skb length is saved in `status_driver_data`, headroom and 4-byte header alignment padding are ensured, the WCID is selected from station, VIF group, or monitor WCID, and `mt7601u_push_txwi()` prepends the TXWI. The skb is handed to `mt7601u_dma_enqueue_tx()`, and a trace event records the descriptor.

Completion removes TXWI and padding, restores original packet length, marks the skb ACKed for mac80211, and calls `ieee80211_tx_status_skb()` under `mac_lock`. Separate TX status work repeatedly fetches hardware status, decodes retry/probe information from packet ID, sends status to mac80211/mt76 helpers, and reschedules while more status may remain.

## Dependencies
The file depends on mac80211 skb control data, local TXWI/rate helpers from other MT7601U headers, DMA enqueueing, register constants, and tracepoints.

## Integration points
mac80211 enters through `mt7601u_tx()` and `mt7601u_conf_tx()`. DMA code owns actual USB submission after enqueue. MAC status helpers provide fetched TX status. WCID state from station/VIF private data determines hardware identity and key/rate context.

## Risks
Header padding must be reversed exactly or completed skbs will be malformed. TX retry reporting is explicitly approximate because hardware status is limited; packet ID encoding has a known MCS0/MCS7 probe collision. Queue stopping/waking is handled outside this file, so enqueue failures must leave ownership clear.

## Test/build signals
Build requires TXWI/rate/status helper declarations from local headers. Runtime signals include successful data transmission, mac80211 TX status callbacks, no skb headroom warnings, and sane EDCA register writes when queue parameters change.
