# Research: sources/linux/drivers/net/wireless/ath/ath10k/htt_tx.c

## Purpose

This file implements HTT host-to-target command and transmit support for ath10k. It allocates TX descriptor resources, tracks pending MSDUs, sends HTT setup commands, formats management and data transmit descriptors, handles 32-bit, 64-bit, and high-latency TX variants, maintains peer-flow-control TXQ state shared with firmware, and chooses the active TX operation table.

## Important APIs/Data Structures

- Public entry points include `ath10k_htt_tx_start`, `ath10k_htt_tx_stop`, `ath10k_htt_tx_free`, `ath10k_htt_tx_destroy`, `ath10k_htt_tx_alloc_msdu_id`, `ath10k_htt_tx_free_msdu_id`, `ath10k_htt_mgmt_tx`, `ath10k_htt_h2t_ver_req_msg`, `ath10k_htt_h2t_stats_req`, `ath10k_htt_tx_fetch_resp`, `ath10k_htt_htc_tx_complete`, `ath10k_htt_hif_tx_complete`, and `ath10k_htt_set_tx_ops`.
- Pending TX is tracked by `htt->pending_tx`, `num_pending_tx`, `num_pending_mgmt_tx`, `max_num_pending_tx`, and `empty_tx_wq`, all guarded by `htt->tx_lock` where required.
- DMA-backed descriptor storage lives in `htt->txbuf` and `htt->frag_desc`, with separate 32-bit and 64-bit layouts: `struct ath10k_htt_txbuf_32`, `struct ath10k_htt_txbuf_64`, `struct htt_msdu_ext_desc`, and `struct htt_msdu_ext_desc_64`.
- Peer-flow-control state uses `htt->tx_q_state` with a DMA-visible count/map table, sequence counter, peer/TID bounds, and mode values such as `HTT_TX_MODE_SWITCH_PUSH_PULL`.
- The file defines `htt_tx_ops_32`, `htt_tx_ops_64`, and `htt_tx_ops_hl` for ring setup, fragment bank setup, data TX, allocation/free hooks, aggregation config, and HL flushing.

## Control Flow

- `ath10k_htt_tx_start` initializes the lock and IDR, skips allocation for high-latency devices, and otherwise allocates continuous TX buffers, optional continuous fragment descriptors, TXQ state memory, and a TX-done FIFO.
- HTT setup commands allocate HTC SKBs, fill command headers, and send through `ath10k_htc_send`. These include version requests, stats requests, fragment descriptor bank configuration, RX ring configuration, aggregation configuration, and TX fetch responses.
- Data TX first allocates an MSDU id, maps the SKB for DMA, computes vdev id and TID, chooses HTT packet type flags from the TXRX mode, handles protected management/raw frames that need MIC tailroom, fills fragment descriptors, and submits an HTC header plus prefetch payload through `ath10k_hif_tx_sg`.
- High-latency TX prepends HTT and data TX descriptors directly to the SKB, optionally allocates host MSDU IDs, increments the SKB reference to cover dual ownership, and sends through `ath10k_htc_send_hl`.
- Management TX is a separate HTT command. It allocates an MSDU id, maps the management frame unless HL rules apply, fills `mgmt_tx` with physical address, length, descriptor id, vdev id, and a header copy, then sends via HTC.
- Stop/free paths flush outstanding queue state, stop HL transport, force-discard pending IDs through `ath10k_txrx_tx_unref`, destroy the IDR, and free DMA resources.

## Dependencies

- Local ath10k headers: `htt.h`, `mac.h`, `hif.h`, `txrx.h`, and `debug.h`.
- Kernel facilities include DMA coherent allocation, streaming DMA mapping, IDR, kfifo, spinlocks, wait queues, SKB headroom manipulation, scatter/gather HIF submission, and endian conversion helpers.
- mac80211 data is consumed from `struct ieee80211_tx_info`, `struct ieee80211_txq`, `struct ieee80211_hdr`, TX control flags, QoS priority, and checksum state.
- Firmware capability and hardware parameters drive continuous fragment descriptors, high-latency behavior, 64-bit target support, peer-flow-control support, off-channel frequency embedding, and management descriptor thresholds.

## Integration Points

- RX setup is initiated from this TX file through `htt_send_rx_ring_cfg_*`, but the RX ring memory and descriptor offsets come from RX and hardware descriptor code.
- `ath10k_txrx_tx_unref`, `ath10k_mac_tx_lock`, `ath10k_mac_tx_unlock`, `ath10k_mac_tx_push_txq`, and `ath10k_mac_tx_push_pending` connect HTT TX accounting to mac80211 queue control.
- Bus/HIF integration is split between HTC command sends and direct HIF scatter/gather sends for fast TX_FRM submission.
- Firmware TX fetch support integrates with `htt_rx.c`: RX handles `TX_FETCH_IND`, pushes mac80211 TXQs, then calls `ath10k_htt_tx_fetch_resp` here.
- `ath10k_htt_set_tx_ops` must be called after hardware/bus parameters are known so later code uses the correct 32-bit, 64-bit, or HL implementation.

## Risks

- DMA ownership is delicate. Mapping failures, send failures, or completion paths must free MSDU IDs and unmap SKBs exactly once.
- Descriptor layout must match target addressing width. Using 32-bit descriptor formats against a 64-bit target, or vice versa, would corrupt firmware physical addresses.
- Pending TX accounting drives queue pause/unpause. Underflow or leaked pending IDs can either stall all TX or allow too many outstanding descriptors.
- Management frames with protected action/deauth/disassoc handling append MIC space based on cipher assumptions; insufficient tailroom or wrong cipher handling can break protected management TX.
- Peer-flow-control TXQ updates write DMA-visible state shared with firmware. Bounds checks, sequence updates, and DMA sync are required for firmware to fetch consistent queue depth.
- High-latency TX relies on SKB reference ownership between mac80211 and HTT completion; changing that path risks use-after-free or leaks.

## Test/Build Signals

- Build signal: all three `ath10k_htt_tx_ops` tables must satisfy the operation structure expected by shared HTT setup code.
- Startup signal: `ath10k_htt_tx_start` should allocate coherent TX buffers, fragment descriptors, TXQ state, and TX-done FIFO without errors on non-HL targets.
- Command signal: version, stats, RX ring config, fragment descriptor bank config, aggregation config, and TX fetch response commands should send without HTC errors.
- Data signal: regular, raw, native-wifi, Ethernet, off-channel, checksum-offload, and management TX should allocate IDs, submit, complete, and unref cleanly.
- Failure signal: warnings about TXQ out-of-bounds peer/TID, txdone FIFO overrun, failed HTT command sends, invalid fragment descriptor memory, or stuck pending TX counters indicate contract or resource issues.
