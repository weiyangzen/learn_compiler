# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp_rx.c

## Purpose

`dp_rx.c` implements the ath11k receive datapath. It owns RX buffer refill and teardown, REO destination and error ring processing, RXDMA/WBM error handling, peer RX TID and PN replay configuration, HTT target-to-host message handling, normal frame reconstruction and delivery to mac80211, software fragment handling/reinjection, monitor/full-monitor receive processing, packet logging, and RX peer statistics.

## Important APIs/Data Structures

- Exported RX processing APIs include `ath11k_dp_process_rx()`, `ath11k_dp_process_rx_err()`, `ath11k_dp_rx_process_wbm_err()`, `ath11k_dp_process_rxdma_err()`, `ath11k_dp_process_reo_status()`, and monitor variants.
- Buffer APIs include `ath11k_dp_rxbufs_replenish()` and `ath11k_dp_rx_mon_status_bufs_replenish()`, backed by per-ring `idr` maps from hardware cookies to skbs.
- Peer/TID APIs include `ath11k_peer_rx_tid_setup()`, `ath11k_peer_rx_tid_delete()`, `ath11k_peer_rx_tid_cleanup()`, `ath11k_dp_rx_ampdu_start()`, `ath11k_dp_rx_ampdu_stop()`, `ath11k_dp_peer_rx_pn_replay_config()`, and `ath11k_peer_rx_frag_setup()`.
- HTT parsing APIs include `ath11k_dp_htt_tlv_iter()` and `ath11k_dp_htt_htc_t2h_msg_handler()`.
- Decap/reconstruction helpers convert hardware-delivered raw, native-WiFi, and Ethernet II frames into forms mac80211 expects, using crypto length helpers and RX descriptor accessors.
- Monitor state is tracked in `ath11k_mon_data`, status-buffer state enums, `dp_full_mon_mpdu` lists, and per-pdev monitor statistics.

## Control Flow

RX setup creates pdev rings, fills refill rings with DMA-mapped skbs, and sends HTT ring setup messages for RXDMA, monitor, and error rings. Normal RX processing drains a REO destination ring, extracts the skb cookie, removes the skb from the refill-ring IDR, unmaps DMA, records descriptor metadata in the skb control block, queues complete MSDUs by radio, and replenishes the number of buffers consumed. Each queued MSDU is validated, possibly coalesced across multiple buffers, annotated with PPDU/rate/security status, undecapsulated as needed, and delivered through `ieee80211_rx_napi()`.

REO/TID setup allocates aligned noncoherent queue descriptors, initializes them with HAL REO queue state, syncs them to the device, and informs firmware through WMI reorder-queue setup. Existing TIDs are updated through REO commands. TID delete sends a REO queue update, then asynchronously flushes/invalidate-caches before freeing descriptor memory. PN replay offload walks active peer TIDs and updates REO queue PN-check fields for supported unicast ciphers.

Error handling is split by source. REO exception ring processing handles fragment-capable descriptors and returns link descriptors. WBM release error processing parses release descriptors, reconstructs selected null-queue or TKIP MIC errors for mac80211, and drops other errors. RXDMA error rings mostly free affected buffers and return link descriptors. REO status processing matches completion command numbers to pending `dp->reo_cmd_list` callbacks.

Monitor flow drains monitor status buffers, parses HAL monitor TLVs into PPDU information, updates peer RX stats, emits pktlog traces, and, when monitor capture is active, correlates status and destination rings. Full monitor mode accumulates MPDUs until an end-of-PPDU marker and matching status buffer, then merges MSDUs, adds radiotap HE/HE-MU/VHT/HT/legacy metadata, and delivers monitor-only frames.

## Dependencies

This file includes Linux FIPS, IEEE 802.11, kernel, and skb headers plus ath11k `core.h`, `debug.h`, `debugfs_htt_stats.h`, `debugfs_sta.h`, `hal_desc.h`, `hw.h`, `dp_rx.h`, `hal_rx.h`, `dp_tx.h`, and `peer.h`. It uses mac80211 RX APIs, timers, NAPI, DMA mapping and sync APIs, IDR, sk_buff queues, REO/HAL descriptor parsers, WMI peer reorder setup, TX-side REO command submission, debugfs filters/stats, pktlog tracepoints, and hardware-parameter callbacks for descriptor layouts.

## Integration Points

`dp_rx.c` sits between hardware rings and mac80211. It receives ring movement from HAL SRNG helpers, gets descriptor parsing from `hal_rx`/hardware ops, uses `dp_tx.c` to send REO commands and HTT ring setup, uses peer lookup/map state from peer code, sends reorder setup through WMI, and reports final frames/status to mac80211. It also feeds debugfs extended stats and packet-log trace paths.

## Risks

The highest risks are lifetime and concurrency bugs. RX skbs are DMA-mapped, stored in IDRs, referenced by hardware cookies, then unmapped and either delivered, freed, or reinjected; every error branch must keep those transitions balanced. REO queue descriptors use asynchronous command callbacks, so freeing descriptor memory too early can race hardware cache flushes. Fragment reassembly holds per-TID state under `base_lock` and timers; ordering mistakes can leak link descriptors or deliver invalid PN sequences. Decapsulation and crypto flag handling are security-sensitive because they determine whether mac80211 performs PN, IV, MIC, and multicast handling. Monitor mode has PPDU correlation and duplicate/stuck-ring workarounds that can regress packet capture or starve ring processing if state transitions are changed carelessly.

## Test/Build Signals

Build coverage should catch descriptor-helper and prototype drift, but meaningful validation is runtime-heavy. Signals include successful association and RX traffic, AMPDU start/stop, key install/remove with PN replay offload, multicast encrypted traffic, fragment handling with FIPS-disabled behavior, no invalid `buf_id` warnings, no RX buffer starvation, and stable RX throughput under NAPI budget pressure. Error-path tests should exercise null queue descriptors, TKIP MIC errors, REO exceptions, WBM release errors, and RXDMA errors. Monitor validation should cover normal and full monitor modes, pktlog traces, radiotap HE/HE-MU metadata, and firmware restart cleanup.
