# Research: sources/linux/drivers/net/wireless/ath/ath10k/htt_rx.c

## Purpose

This file implements the ath10k HTT target-to-host receive side and much of the shared TX/RX completion polling path. It owns RX ring allocation/refill, in-order and low-latency RX indication handling, A-MSDU/MPDU reconstruction, decapsulation into mac80211 frames, RX metadata population, PN/replay checks for selected paths, TX completion processing, peer/security indications, peer TX stats ingestion, and selection of RX operation variants for 32-bit, 64-bit, and high-latency targets.

## Important APIs/Data Structures

- Public entry points include `ath10k_htt_rx_alloc`, `ath10k_htt_rx_free`, `ath10k_htt_rx_ring_refill`, `ath10k_htt_t2h_msg_handler`, `ath10k_htt_htc_t2h_msg_handler`, `ath10k_htt_rx_hl_indication`, `ath10k_htt_txrx_compl_task`, `ath10k_htt_rx_pktlog_completion_handler`, and `ath10k_htt_set_rx_ops`.
- `struct ath10k_htt` and its `rx_ring`, `rx_status`, `rx_msdus_q`, `rx_indication_head`, `rx_in_ord_compl_q`, `txdone_fifo`, and `tx_fetch_ind_q` fields are the main state carriers.
- RX ring storage is split between `netbufs_ring`, physical address rings, `alloc_idx`, `fill_cnt`, and an `skb_table` hash for in-order RX lookup by physical address.
- RX frame parsing depends on firmware descriptors such as `struct htt_rx_desc`, `struct htt_rx_indication`, `struct htt_rx_in_ord_ind`, `struct htt_rx_indication_hl`, `struct htt_hl_rx_desc`, `struct htt_rx_fragment_indication`, and RX descriptor sub-blocks accessed through `hw->rx_desc_ops`.
- The file defines `htt_rx_ops_32`, `htt_rx_ops_64`, and `htt_rx_ops_hl`, abstracting physical address ring width and high-latency fragment processing behind `struct ath10k_htt_rx_ops`.

## Control Flow

- Allocation initializes the RX ring, DMA-visible physical address ring, fill retry timer, locks, queues, and optional hash table state. `ath10k_htt_rx_ring_refill` posts SKBs to firmware by DMA-mapping them, recording physical addresses, and publishing the updated firmware allocation index after a memory barrier.
- Incoming HTT messages enter `ath10k_htt_t2h_msg_handler`. It translates the firmware message id through the configured HTT operation version table, dispatches RX, TX completion, peer map/unmap, security, BA, pktlog, credit, channel, fetch, mode switch, and peer-stat events, and returns whether the caller should free the SKB.
- Low-latency RX indications increment `num_mpdus_ready`; `ath10k_htt_txrx_compl_task` later drains ready MPDUs via `ath10k_htt_rx_handle_amsdu`, decapsulates and filters frames, queues completed MSDUs, drains TX completions, handles firmware TX fetch requests, and refills RX buffers.
- In-order RX indications are queued from the message handler, then processed under `rx_ring.lock`. Physical addresses are popped into SKB lists, offloaded frames go through a special short-header path, and normal frames are extracted A-MSDU by A-MSDU before PPDU metadata, filtering, MPDU processing, and enqueue.
- High-latency RX indications are queued and processed by `ath10k_htt_rx_hl_indication`; the HL path parses embedded firmware descriptors, does PN/replay checks when requested, handles fragment indications, and submits frames to mac80211.
- TX completion events are decoded into `struct htt_tx_done`; normal devices push them through `txdone_fifo`, while high-latency devices can immediately call `ath10k_txrx_tx_unref`.

## Dependencies

- Local ath10k headers: `core.h`, `htc.h`, `htt.h`, `txrx.h`, `debug.h`, `trace.h`, and `mac.h`.
- Kernel networking and DMA primitives: `sk_buff`, `sk_buff_head`, `kfifo`, `idr` users through HTT state, timers, atomics, spinlocks, DMA map/unmap/sync, hash tables, and memory barriers.
- mac80211/cfg80211 integration is direct through `ieee80211_rx`, `ieee80211_rx_status`, BA session helpers, `ieee80211_sta_register_airtime`, TXQ scheduling helpers, and rate/channel status fields.
- Hardware-specific descriptor access is delegated through `struct ath10k_hw_params` and `hw->rx_desc_ops`, so descriptor layout changes are isolated outside this file.

## Integration Points

- HTC/HIF delivery integrates through `ath10k_htt_t2h_msg_handler`, `ath10k_htt_htc_t2h_msg_handler`, and completion handlers exported to bus-specific code.
- The TX path depends on this file for HTT TX completions, management TX completions, firmware TX fetch handling, peer TX stats, and TX mode switch indications.
- mac80211 receives frames after `ath10k_process_rx` and `ath10k_htt_rx_h_queue_msdu` populate status, decrypt flags, checksum flags, channel/rate/signal metadata, and decapsulated headers.
- Peer state in `ar->data_lock` is updated or consumed for peer map/unmap, BA sessions, PN tracking, RX/TX stats, and security indications.
- RX ops selection in `ath10k_htt_set_rx_ops` must match the target type selected by the hardware parameters and bus layer.

## Risks

- RX ring corruption is high impact. The code relies on lock coverage, valid firmware indices, `fill_cnt` accounting, DMA unmap symmetry, and a memory barrier before publishing `alloc_idx`.
- In-order physical address handling can enter `rx_confused` on impossible or inconsistent firmware data; once set, RX processing intentionally fails until recovery.
- Descriptor parsing is firmware-layout-sensitive. Wrong `rx_desc_ops`, bad offset calculations, or 32-bit/64-bit path mismatch can corrupt skb data or metadata.
- Decapsulation and crypto trimming touch packet headers directly. Off-by-one errors in IV/MIC/ICV stripping, A-MSDU subframe handling, or raw/native-wifi/Ethernet conversion can produce malformed frames or security regressions.
- PN/replay handling depends on peer lookup, TID state, multicast checks, and fragment sequencing. Locking or state reset mistakes can either drop valid traffic or accept replays.
- NAPI budget handling mixes RX delivery, hardware draining, TX completions, and TX fetch requests; incorrect quota signaling can starve work or spin the poll loop.

## Test/Build Signals

- Build signal: this file must compile with the selected ath10k HTT structures, RX descriptor ops, and exported symbols used by bus modules.
- Runtime boot signal: successful `ath10k_htt_rx_alloc`, RX ring configuration from the TX file, and recurring `ath10k_htt_rx_ring_refill` without refill retry storms indicate basic RX ring health.
- RX data signal: traffic should reach mac80211 with plausible channel, signal, rate, checksum, and decrypt flags across raw, native-wifi, Ethernet, offload, in-order, LL, and HL modes where applicable.
- TX completion signal: pending TX IDs should drain, `txdone_fifo` should not overrun, management pending counters should return to zero, and airtime/TX stats should update for valid peer events.
- Failure signal: warnings about invalid RX ring indices, invalid in-order indications, failed paddr pops, corrupted HTT events, invalid peers, replay checks, or `rx_confused` point to firmware/descriptor/ring contract problems.
