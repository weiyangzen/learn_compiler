# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rs.c

## Purpose

`rs.c` implements the host-driver rate-control algorithm for Intel iwlwifi MVM when firmware TLC offload is not active, plus the shared dispatch wrappers that select driver RS versus firmware RS. It registers a mac80211 `rate_control_ops`, initializes per-station rate-scaling state, consumes TX status feedback, updates sliding-window throughput statistics, searches across rate "columns" such as legacy/SISO/MIMO/SGI/antenna choices, builds firmware link-quality retry tables, and exposes debugfs diagnostics and test controls.

The file also contains shared helpers used by RX and firmware RS paths, including RSSI tracking, debug frame statistics, rate pretty-printing, and the top-level `iwl_mvm_rs_rate_init()` and `iwl_mvm_tx_protection()` dispatchers.

## Important APIs/Data Structures

- `iwl_mvm_rs_rate_init()` is the public rate-init entry point. It calls `iwl_mvm_rs_fw_rate_init()` for TLC offload or `rs_drv_rate_init()` for driver-managed RS.
- `iwl_mvm_rs_tx_status()` is the public TX-status entry point used by the mac80211 callback and MVM TX paths. It serializes updates with `lq_sta->pers.lock` and delegates to `__iwl_mvm_rs_tx_status()`.
- `iwl_mvm_rate_control_register()` and `iwl_mvm_rate_control_unregister()` register/unregister `rs_mvm_ops_drv` with mac80211.
- `struct iwl_lq_sta` is the central driver RS state: active/search table IDs, search state, success/failure counters, RSSI-derived optimal-rate data, supported rate masks, current `struct iwl_lq_cmd`, two `struct iwl_scale_tbl_info` tables, aggregation/TPC state, and persistent debug/RSSI/statistics fields.
- `struct iwl_scale_tbl_info` represents one rate table, holding current `struct rs_rate`, column ID, expected-throughput table, per-rate history windows, and per-TPC-reduction history windows.
- `struct rs_rate` is the internal normalized rate representation: rate index, table type, antenna mask, bandwidth, SGI, LDPC, STBC, and beamforming flags.
- `rs_tx_columns[]` defines the search graph between legacy, SISO, MIMO2, antenna A/B, and SGI columns, plus policy checks for antenna availability, HT support, SGI capability, SMPS, BT coexistence, and MIMO disablement.

## Control Flow

Driver RS setup begins in `rs_drv_rate_init()`. It clears non-persistent `iwl_lq_sta` state, records the firmware station ID, resets A-MSDU defaults and history windows, computes active legacy/SISO/MIMO2 rate masks from station supported rates and HT/VHT capabilities, detects LDPC/STBC/beamformer capability, chooses antenna masks, enables aggregation by default, and calls `rs_initialize_lq()`.

`rs_initialize_lq()` selects an initial rate using recent per-chain RSSI if available. It may start in VHT/HT SISO for good RSSI or fall back to legacy, initializes the user-visible optimal-rate estimator, derives the current column, attaches the matching expected-throughput table, fills an `iwl_lq_cmd`, and sends it to firmware with `iwl_mvm_send_lq_cmd()`.

TX feedback enters through `rs_drv_mac80211_tx_status()` and `iwl_mvm_rs_tx_status()`. `__iwl_mvm_rs_tx_status()` ignores uninitialized state, aggregate frames without status, stale LQ colors, and malformed hardware rates. It converts firmware rates back to `struct rs_rate`, matches the current LQ command against the active or search table, then updates per-rate and per-TPC sliding windows. Aggregate feedback is counted from `ampdu_len` and `ampdu_ack_len`; non-aggregate retry feedback walks the LQ retry table entry by entry. The function updates total success/failure counters while staying in a column and then calls `rs_rate_scale_perform()`.

`rs_rate_scale_perform()` is the main decision engine. It uses the active table or search table depending on `search_better_tbl`, waits until the current rate has enough success/failure history, computes current/adjacent throughput, chooses rate up/down/stay with `rs_get_rate_action()`, optionally performs transmit-power-control changes, updates A-MSDU limits, and sends a new LQ table when needed. If it is time to search, it stores current throughput, selects the next unvisited allowed column with `rs_get_next_column()`, initializes the search table through `rs_switch_to_column()`, clears windows, and programs the trial LQ table. A successful search promotes the search table to active; a failed one reverts to the previous active table.

LQ table construction is handled by `rs_fill_lq_cmd()`, `rs_build_rates_table()`, and `rs_fill_rates_for_column()`. The generated retry sequence starts with the chosen rate/column, walks downward within the column, then falls back to lower columns and legacy rates while optionally toggling antennas. `rs_set_lq_ss_params()` manages single-stream STBC/BFER permissions and enforces that only one station gets BFER allowance, with AP/P2P GO prioritized above P2P client and station roles.

## Dependencies

The file includes kernel networking/skbuff/workqueue headers, mac80211, `rs.h`, `fw-api.h`, `sta.h`, `iwl-op-mode.h`, `mvm.h`, and `debugfs.h`. It depends on firmware rate bit definitions and LQ command layouts from `fw-api.h`, MVM station/vif structures from `sta.h` and `mvm.h`, and rate-control type declarations from `rs.h`.

External helpers include `iwl_mvm_send_lq_cmd()`, `iwl_mvm_has_tlc_offload()`, `iwl_mvm_rs_fw_rate_init()`, `rs_fw_get_max_amsdu_len()`, `iwl_mvm_bt_coex_*()` policy helpers, `iwl_mvm_coex_agg_time_limit()`, `iwl_mvm_vif_low_latency()`, `ieee80211_stop_tx_ba_session()`, `ieee80211_start_tx_ba_session()`, and mac80211 station iteration/debugfs utilities.

## Integration Points

- mac80211 calls `rs_mvm_ops_drv` callbacks: `tx_status`, `get_rate`, `alloc`, `alloc_sta`, `free_sta`, `rate_update`, and optional `add_sta_debugfs`.
- MVM station management calls `iwl_mvm_rs_rate_init()` after station/link setup.
- RX code calls `rs_update_last_rssi()` to feed recent RSSI into initial and reported-rate decisions.
- TX completion paths provide packed `status_driver_data[0]` and `[1]`, where `RS_DRV_DATA_*` encodes reduced TX power, LQ color, and response hardware rate.
- Firmware receives `iwl_lq_cmd` retry tables from `iwl_mvm_send_lq_cmd()`.
- Debugfs exposes rate table, per-rate windows, driver TX statistics, forced fixed rate, forced reduced TX power, and single-stream forcing.

## Risks

- The active/search table logic is stateful and timing-sensitive. Incorrect LQ color handling or table matching can pollute the wrong history window or repeatedly resync firmware.
- Sliding-window thresholds determine when rate decisions are valid; changing constants can create unstable oscillation, slow convergence, or overly aggressive downscaling.
- Rate conversion between `struct rs_rate` and firmware `rate_n_flags` is dense and bitfield-heavy. Mistakes can produce invalid NSS, antenna, bandwidth, STBC, LDPC, or VHT/HT encodings.
- A-MSDU enablement is tied to selected rate, scale action, HE support, and firmware offload assumptions. Incorrect limits can break aggregation behavior.
- TPC decisions use a separate history indexed by reduced power. Bad reduced-TPC values are guarded, but policy changes can keep a station at too little power or prevent expected power savings.
- The driver path mostly uses `sta->deflink`, so MLO support is limited relative to the firmware offload path.
- Debugfs fixed-rate and force controls bypass normal RS behavior and can mask algorithmic bugs during testing.

## Test/Build Signals

Compilation should cover driver RS without TLC offload, TLC offload dispatch, `CONFIG_MAC80211_DEBUGFS`, and `CONFIG_IWLWIFI_DEBUGFS`. Important build warnings would involve bit shifts, endian conversions, enum coverage, format strings in debugfs, and `container_of()` assumptions.

Runtime test signals include successful mac80211 rate-control registration, initial `iwl_lq_cmd` acceptance, TX-status updates without color mismatch storms, stable transitions through `RS_STATE_STAY_IN_COLUMN`, `RS_STATE_SEARCH_CYCLE_STARTED`, and `RS_STATE_SEARCH_CYCLE_ENDED`, correct BA session start requests, and debugfs rate tables matching expected fallback order. Functional scenarios should cover legacy-only, HT, VHT 20/40/80/160 MHz, SGI, STBC, BFER, BT coexistence restrictions, idle reinit, aggregate and non-aggregate TX status, and TPC changes.
