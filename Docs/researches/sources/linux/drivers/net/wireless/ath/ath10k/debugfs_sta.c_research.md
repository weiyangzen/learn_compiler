# Research: sources/linux/drivers/net/wireless/ath/ath10k/debugfs_sta.c

## Purpose

This file implements per-station ath10k debugfs support and per-station statistics update helpers. It exposes station-level controls for manual aggregation management, peer debug triggering, peer power-save state, per-TID RX counters, and optional extended TX statistics. It also receives RX accounting signals from the data path and firmware statistics paths and folds them into `struct ath10k_sta` fields.

## Important APIs/data structures

- `ath10k_sta_update_rx_tid_stats_ampdu()` updates A-MPDU subframe distribution for a peer/TID using `struct htt_rx_indication_mpdu_range`.
- `ath10k_sta_update_rx_tid_stats()` updates per-TID RX totals, local drop counts, error counts, queued counts, and A-MSDU distribution from the first 802.11 header and RX data-path counters.
- `ath10k_sta_update_rx_duration()` dispatches to normal or extended firmware peer-stat list walkers and accumulates `arsta->rx_duration`.
- Debugfs file operations:
  - `aggr_mode` read/write controls `arsta->aggr_mode`.
  - `addba`, `addba_resp`, and `delba` write-only files issue WMI aggregation management commands.
  - `peer_debug_trigger` triggers firmware peer/TID logging through a WMI peer parameter.
  - `peer_ps_state` reads cached station power-save state.
  - `dump_tid_stats` renders `struct ath10k_sta_tid_stats`.
  - `tx_stats` renders `struct ath10k_htt_tx_stats` when peer stats and extended TX stats are enabled.
- `ath10k_sta_add_debugfs()` is the integration entry point called when a station debugfs directory is created.

## Control flow

RX statistic updates first validate TID and enabled statistic mask, then locate the station either by peer ID (`ath10k_peer_find_by_id`) or MAC address (`ieee80211_find_sta_by_ifaddr`). Updates run under RCU and use `ar->data_lock` for station-private counter mutation.

Aggregation debugfs writes parse simple numeric input, validate TID ranges where relevant, lock `ar->conf_mutex`, check `ar->state == ATH10K_STATE_ON`, and then call WMI helpers. Manual ADD/DELBA operations are no-ops from the user's perspective unless `arsta->aggr_mode` is `ATH10K_DBG_AGGR_MODE_MANUAL`.

Statistic read paths allocate a temporary text buffer, lock driver state, snapshot counters under `data_lock` where needed, and return via `simple_read_from_buffer()`. `ath10k_sta_add_debugfs()` unconditionally registers most station files and conditionally registers `tx_stats`.

## Dependencies

This file depends on ath10k core station/vif state from `core.h`, WMI command helpers from `wmi-ops.h`, RX/HTT data structures from `txrx.h` and included headers, and debug feature gating from `debug.h`. It uses mac80211 station lookup and 802.11 header helpers, Linux debugfs file operations, RCU, mutexes, spinlocks, `simple_read_from_buffer()`, and user-buffer parsing helpers.

## Integration points

The RX data path calls the exported update helpers after RX indication processing. Firmware statistics collection feeds `ath10k_sta_update_rx_duration()`. mac80211 station debugfs setup calls `ath10k_sta_add_debugfs()`, which binds debugfs files to `struct ieee80211_sta` via `file->private_data`. WMI is the command channel for aggregation and peer-debug actions.

## Risks

The debugfs write interfaces directly influence aggregation sessions and should remain gated by driver state and manual aggregation mode. The statistic renderers depend on fixed buffer estimates; adding more counters without adjusting buffer sizes could truncate output. Peer and station lifetime correctness depends on the current RCU and locking pattern. TID handling intentionally permits `IEEE80211_NUM_TIDS` for non-QoS aggregate storage in some paths, while debugfs aggregation commands restrict to 0-15.

## Test/build signals

Build signals are compile coverage of debugfs file operation signatures, WMI helper prototypes, and referenced ath10k station/stat structures. Runtime signals include successful creation of station debugfs files, readable `dump_tid_stats`, `peer_ps_state`, and optional `tx_stats`, valid parsing of manual `addba`/`delba` inputs, and absence of warnings from failed WMI calls during on-device aggregation testing.
