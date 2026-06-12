# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/rs.c

## Purpose

This file implements the DVM generation iwlwifi rate scaling algorithm registered with mac80211 as `iwl-agn-rs`. It chooses the initial TX rate exposed to mac80211, consumes TX status callbacks, maintains per-station rate success windows, and programs firmware link-quality retry tables through `iwl_send_lq_cmd()`.

The implementation handles legacy, SISO, MIMO2, and MIMO3 rate tables, antenna selection, short guard interval decisions, HT20/HT40 selection, aggregation-aware throughput estimates, and Bluetooth coexistence restrictions. It also provides debugfs controls for inspecting and forcing per-station rate behavior when `CONFIG_MAC80211_DEBUGFS` is enabled.

## Important APIs and Data Structures

- `iwl_rates[]`: exported rate metadata table mapping driver rate indices to legacy PLCP, HT PLCP, IEEE rate values, and previous/next rate walk indices.
- `rate_control_ops rs_ops`: mac80211 rate-control registration object. Its main callbacks are `rs_tx_status()`, `rs_get_rate()`, `rs_alloc_sta()`, and `rs_rate_init_stub()`.
- `iwlagn_rate_control_register()` / `iwlagn_rate_control_unregister()`: register and unregister the `iwl-agn-rs` algorithm with mac80211.
- `iwl_rs_rate_init()`: initializes an `iwl_lq_sta` after a firmware station has been added, calculates supported legacy/SISO/MIMO rate masks, and sends the first link-quality command.
- `rs_tx_status()`: consumes mac80211 TX status, validates it against the current firmware retry table, updates success windows, and invokes the scaling decision engine.
- `rs_rate_scale_perform()`: core algorithm for in-table rate changes and cross-table modulation searches.
- `rs_fill_link_cmd()`: builds the firmware `iwl_link_quality_cmd` retry table from a chosen `rate_n_flags` seed.
- `struct iwl_lq_sta`, `struct iwl_scale_tbl_info`, `struct iwl_rate_scale_data`, and `struct iwl_traffic_load` are declared in `rs.h` and are the central mutable state.

## Control Flow

Initialization begins when mac80211 allocates station rate-control data through `rs_alloc_sta()`, which returns the station private `lq_sta`. The driver later calls `iwl_rs_rate_init()` after the station exists in firmware. That routine clears both active/search history tables, computes supported rate masks from `sta->deflink.supp_rates` and HT MCS masks, selects a low starting rate, then calls `rs_initialize_lq()` to derive the active table and send a synchronous initial `REPLY_TX_LINK_QUALITY_CMD`.

For transmission, `rs_get_rate()` translates the last selected driver `rate_n_flags` into mac80211 `info->control.rates[0]`. It also applies user rate-mask limits from `txrc->rate_idx_mask`, maps HT MCS indices across OFDM/CCK layout differences, and falls back to mac80211's lowest rate if the cached rate is invalid.

When status returns, `rs_tx_status()` ignores non-data, no-ACK, and incomplete aggregation status. It compares the reported first rate and flags against the first entry in the current link-quality command. Mismatches are treated as stale firmware status; repeated misses trigger an async LQ resend. Matching status updates the active or search table with `rs_collect_tx_data()`, including per-retry legacy attempts and AMPDU aggregate counts, then calls `rs_rate_scale_perform()`.

`rs_rate_scale_perform()` chooses the table to analyze: the active table unless a search table is currently being tested. It updates traffic-load history by TID, decides whether aggregation is active, calculates current and adjacent throughput from sliding windows, and may scale down/up within the same modulation table. If enough evidence exists and search is permitted, it calls one of `rs_move_legacy_other()`, `rs_move_siso_to_other()`, `rs_move_mimo2_to_other()`, or `rs_move_mimo3_to_other()` to build a candidate search table. Successful search tables are pushed to firmware and later accepted or rejected based on measured average throughput.

The search helpers cycle through antenna changes, SISO/MIMO transitions, MIMO3 downgrades/upgrades, and SGI toggles. They are constrained by peer HT capability, SMPS mode, local TX chain count, `iwl_tx_ant_restriction()`, HT enablement, HT40 allowance, and Bluetooth coexistence state.

## Dependencies

This file depends on mac80211 for rate-control callbacks, station capabilities, TX status fields, BA session control, and debugfs integration. It depends on DVM driver state from `struct iwl_priv`, firmware command helpers through `iwl_send_lq_cmd()`, antenna helpers and rate bit definitions from `agn.h`/`commands.h`, station context data from `struct iwl_station_priv`, and HT/RXON policy through `iwl_is_ht40_tx_allowed()`, `iwl_ht_enabled()`, and `iwl_tx_ant_restriction()`.

Runtime behavior is also coupled to Bluetooth coexistence fields in `priv`, aggregation state in `priv->tid_data`, valid antenna masks from NVM data, and firmware link-quality command layout.

## Integration Points

- `sta.c` calls `iwl_rs_rate_init()` after adding a station and sends LQ commands via `iwl_send_lq_cmd()`.
- mac80211 calls `rs_get_rate()` before TX and `rs_tx_status()` after TX completion.
- Firmware receives link-quality retry tables through `REPLY_TX_LINK_QUALITY_CMD`.
- Aggregation decisions integrate with mac80211 through `ieee80211_start_tx_ba_session()` and `ieee80211_stop_tx_ba_session()`.
- Bluetooth coexistence changes can force LQ resends and queue `priv->bt_full_concurrency`.
- Debugfs entries expose rate tables, statistics windows, current bit rate, and a fixed-rate override.

## Risks

- Rate status/table mismatches are expected during async firmware changes, but excessive mismatches can hide firmware synchronization bugs or cause repeated LQ resends.
- The algorithm relies on many implicit index mappings between mac80211 MCS indices, firmware PLCP values, and the driver's mixed CCK/OFDM table. Off-by-one errors would select wrong rates.
- Search-table acceptance uses measured throughput windows with minimum sample thresholds; too few or biased samples can produce oscillation or slow adaptation.
- Bluetooth coexistence and antenna restrictions override normal MIMO progression, so changes in coexistence state can unexpectedly degrade throughput.
- Greenfield is forcibly disabled by `rs_use_green()` due to a known interaction with SISO+SGI; re-enabling it would need careful interoperability testing.
- Debugfs fixed-rate programming can leave the device in abnormal rate behavior until module reload, as the file comments state.

## Test and Build Signals

Build coverage requires the DVM iwlwifi driver with mac80211, firmware command structures, and optional `CONFIG_MAC80211_DEBUGFS`. Compile-sensitive areas include endian annotations, rate-control callback signatures, and debugfs file operation signatures.

Runtime signals include stable association throughput, absence of repeated `initial rate ... does not match` logs, successful `REPLY_TX_LINK_QUALITY_CMD` sends, correct BA session startup under eligible traffic, and debugfs rate table output matching active firmware behavior. Important negative tests include no-ACK frames, AMPDU status without per-aggregate details, HT-disabled channels with stale HT LQ tables, high Bluetooth traffic, and single-antenna restrictions.
