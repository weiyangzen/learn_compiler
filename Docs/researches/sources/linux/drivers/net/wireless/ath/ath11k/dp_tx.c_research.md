# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp_tx.c

## Purpose

`dp_tx.c` implements ath11k transmit datapath enqueue, completion, per-peer TX stats, REO command submission, and HTT host-to-target control messages for ring setup, target version negotiation, PPDU/extended stats, RX filtering, and monitor/full-monitor configuration.

## Important APIs/Data Structures

- `ath11k_dp_tx()` maps a mac80211 skb into a TCL data command descriptor and advances the selected source ring.
- `ath11k_dp_tx_completion_handler()` drains WBM/TCL completion rings into a per-ring status FIFO and completes skbs.
- `ath11k_dp_tx_update_txcompl()` and `ath11k_dp_tx_cache_peer_stats()` convert HAL/HTT completion metadata into mac80211 rate info and debugfs stats.
- `ath11k_dp_tx_send_reo_cmd()` submits HAL REO commands and records callback context in `dp->reo_cmd_list`.
- `ath11k_dp_tx_htt_srng_setup()`, `ath11k_dp_tx_htt_rx_filter_setup()`, `ath11k_dp_tx_htt_monitor_mode_ring_config()`, and `ath11k_dp_tx_htt_rx_full_mon_setup()` build HTT control skbs for firmware.
- `ath11k_dp_tx_get_encrypt_type()` maps WLAN cipher suites to HAL encryption types.

## Control Flow

Transmit enqueue starts by rejecting crash-flush and unsupported non-data frames, choosing a TCL ring, allocating an IDR `msdu_id`, filling `struct hal_tx_info`, optionally transforming QoS native-WiFi headers, DMA-mapping the skb, and writing a TCL descriptor under the SRNG lock. If the first TCL ring is full and hardware parameters allow retry, it tries another ring before failing.

Completion flow reads WBM release descriptors from the status ring, parses source/status/peer/rate fields, removes the skb from the ring IDR, decrements `num_tx_pending`, unmaps DMA, fills mac80211 TX status, and calls `ieee80211_tx_status_ext()`. Firmware-originated HTT completions are handled by `ath11k_dp_tx_process_htt_tx_complete()` and can either report ACK status or free internal buffers for reinject/inspect cases.

Control-message flow allocates HTC skbs, fills HTT command structures, and sends them on `ab->dp.eid`. Version request waits on `dp->htt_tgt_version_received` and validates the major version. Ring/filter setup converts HAL ring identities to HTT ring type/id pairs before programming firmware.

## Dependencies

This file depends on `core.h`, `dp_tx.h`, `debug.h`, `debugfs_sta.h`, `hw.h`, `peer.h`, and `mac.h`. It uses Linux `idr`, DMA mapping, spinlocks, completions, skbs, mac80211 TX status APIs, HTT command structs, HAL SRNG helpers, HAL TX descriptor setup, WMI service bits, and hardware-parameter callbacks.

## Integration Points

`dp_tx.c` receives packets from the mac80211-facing ath11k TX path and returns completion status back to mac80211. It integrates with RX through REO commands and monitor RX filter configuration. It integrates with firmware through HTC/HTT messages and with debugfs through extended TX stats. HAL SRNG functions in `hal.c` provide the ring access primitives used for TCL and WBM rings.

## Risks

Primary risks are ownership and synchronization errors: IDR entries must match completion cookies, DMA maps must be unmapped exactly once, and `num_tx_pending` must be decremented on all completion paths. Ring retry and descriptor-full paths can leak IDR or DMA state if modified carelessly. HTT ring-id mapping is hardware-generation sensitive, and monitor configuration has several branches based on `rxdma1_enable`, `rx_mac_buf_ring`, and `full_monitor_mode`. Completion status parsing reuses a `struct hal_tx_status` in a loop, so future changes must preserve per-descriptor initialization expectations.

## Test/Build Signals

Build signals include descriptor macro and HTT struct compatibility. Runtime signals include successful HTT version negotiation, stable data TX under load, no `tx completion for unknown msdu_id` warnings, correct ACK/no-ACK reporting, absence of DMA mapping leaks, working REO command callbacks during RX aggregation cleanup, and monitor-mode filters producing expected RX status traffic.
