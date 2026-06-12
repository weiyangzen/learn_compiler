# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs_sta.c

## Purpose

`debugfs_sta.c` adds per-station debugfs controls and counters for ath11k stations. It exposes station TX/RX stats, HTT peer stats, peer packet logging, manual aggregation controls, peer power-save state/duration, optional CFR capture controls, and peer-specific HTT stats reset. It also bridges datapath TX completion handling into the debugfs extended TX stats accounting path.

## Important APIs And Data Structures

- `ath11k_debugfs_sta_add_tx_stats()` updates `struct ath11k_htt_tx_stats` attached to `struct ath11k_sta` from `struct ath11k_per_peer_tx_stats` and the current `struct rate_info`.
- `ath11k_debugfs_sta_update_txcompl()` delegates completion processing to `ath11k_dp_tx_update_txcompl()`.
- `ath11k_debugfs_sta_op_add()` registers all per-station debugfs files under the mac80211 station directory.
- File operations include `fops_tx_stats`, `fops_rx_stats`, `fops_htt_peer_stats`, `fops_peer_pktlog`, `fops_aggr_mode`, `fops_addba`, `fops_addba_resp`, `fops_delba`, `fops_htt_peer_stats_reset`, `fops_peer_ps_state`, `fops_current_ps_duration`, `fops_total_ps_duration`, and optional `fops_peer_cfr_capture`.
- The station-private object path is consistent: `struct ieee80211_sta` -> `ath11k_sta_to_arsta()` -> `struct ath11k_sta` -> `arvif` -> `struct ath11k`.

## Control Flow

- TX stats update starts by checking `arsta->tx_stats`, derives GI, MCS, bandwidth, and NSS from `arsta->txrate`, then accumulates success, failure, retry, and AMPDU counters by HE/VHT/HT/legacy mode. It also updates bandwidth, NSS, GI, duration, BA-failure, and ack-failure totals.
- `tx_stats` debugfs read allocates an 8 KiB buffer, takes `conf_mutex`, snapshots `arsta->tx_stats` under `ar->data_lock`, formats per-mode and per-counter histograms, and returns data through `simple_read_from_buffer()`.
- `rx_stats` debugfs read formats `struct ath11k_rx_peer_stats` under `ar->ab->base_lock`, including MSDU/MPDU counters, GI, bandwidth, coding, preamble, reception type, TID, MCS, NSS, duration, DCM, and RU counts.
- HTT peer stats open validates the currently selected HTT stats type, allocates a `debug_htt_stats_req`, stores peer address and type, invokes `ath11k_debugfs_htt_stats_req()`, and attaches the request to the file. Release frees it and clears `ar->debug.htt_stats.stats_req`.
- Peer packet logging parses an integer enable flag, records the selected peer address in `ar->debug`, and sends `ath11k_wmi_pdev_peer_pktlog_filter()`.
- Aggregation controls set manual/auto mode and issue WMI ADDBA, ADDBA response, DELBA, or clear-response commands only when the device is on and the station is in manual aggregation mode.
- Peer stats reset builds `htt_ext_stats_cfg_params` with MAC-address request mode and reset flag, then sends `ath11k_dp_tx_htt_h2t_ext_stats_req()`.
- Optional CFR write parses enable, bandwidth, period, and method, validates support and limits, sends WMI peer CFR capture config, and updates per-peer plus global CFR counts.
- Power-save debugfs reads use `ar->data_lock` and jiffies deltas to expose current and total peer power-save duration.

## Dependencies

- Includes `debugfs_sta.h`, `core.h`, `peer.h`, `debug.h`, `dp_tx.h`, and `debugfs_htt_stats.h`.
- Depends on mac80211 types and debugfs file operation conventions.
- Uses WMI helpers for peer pktlog, aggregation control, CFR capture, and service-bit gating.
- Uses datapath TX helpers for TX completion and HTT extended stats requests.
- Uses kernel synchronization primitives: `mutex_lock(&ar->conf_mutex)`, `spin_lock_bh(&ar->data_lock)`, `spin_lock_bh(&ar->ab->base_lock)`, and CFR-specific locking.

## Integration Points

- `ath11k_debugfs_sta_op_add()` is the hook expected by the driver's mac80211 station debugfs integration when debugfs support is enabled.
- TX completion and per-peer TX stats from datapath feed the station debugfs counters through `ath11k_debugfs_sta_add_tx_stats()` and `ath11k_debugfs_sta_update_txcompl()`.
- HTT peer stats share global `ar->debug.htt_stats` state with the debugfs HTT stats request/response path.
- Service bits in `ar->ab->wmi_ab.svc_map` gate optional files for peer stats reset, CFR capture, and peer power-save duration.
- User writes to debugfs become WMI or HTT host-to-target messages that affect firmware behavior for a specific station.

## Risks

- TX stats indexing trusts `mcs`, `bw`, `nss`, and `gi` derived from `txrate`; invalid or stale rate data could index outside expected dimensions if not constrained elsewhere.
- `ath11k_dbg_sta_dump_tx_stats()` uses a fixed 8 KiB buffer for many counters. It clamps `len` after formatting, but long output risks truncation and relies on `scnprintf()` bounds.
- HTT peer stats use a single `ar->debug.htt_stats.stats_req` pointer, so concurrent opens or overlapping debugfs requests can conflict unless serialized by higher-level usage.
- CFR peer count decrement runs on disable paths; bad state synchronization could underflow or desynchronize `cfr_enabled_peer_cnt`.
- Debugfs writes can trigger firmware state changes. Input validation is present, but incorrect service-bit assumptions or device state transitions can return partial success-like behavior, especially where disabled/off states return `count`.

## Test And Build Signals

- Build with `CONFIG_ATH11K_DEBUGFS=y` and optionally `CONFIG_ATH11K_CFR=y` to cover all file operations.
- Runtime smoke tests should confirm station debugfs directory contains files gated by extended TX/RX stats settings and WMI service bits.
- Read tests: `tx_stats`, `rx_stats`, `htt_peer_stats`, `peer_pktlog`, `aggr_mode`, `peer_ps_state`, and power-save duration files should return bounded text and stable errors when stats are unavailable.
- Write tests: peer pktlog enable/disable, aggregation mode transitions, ADDBA/DELBA commands, HTT peer stats reset, and CFR capture validation should return either `count` or clear negative errors while logging WMI failures.
