# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/sta.c

## Purpose
`sta.c` implements the non-MLD iwlwifi MVM station lifecycle and the firmware-facing station table operations. It adds, updates, removes, drains, and disables stations; manages internal AUX/sniffer/broadcast/multicast stations; allocates and tears down transmit queues; controls RX/TX aggregation; installs and removes station keys; and bridges AP power-save events to firmware commands.

## Important APIs/data structures
- Public station APIs include `iwl_mvm_find_free_sta_id()`, `iwl_mvm_sta_init()`, `iwl_mvm_add_sta()`, `iwl_mvm_rm_sta()`, `iwl_mvm_rm_sta_id()`, `iwl_mvm_sta_send_to_fw()`, and `iwl_mvm_realloc_queues_after_restart()`.
- Queue APIs include `iwl_mvm_sta_ensure_queue()`, `iwl_mvm_add_new_dqa_stream_wk()`, `iwl_mvm_tvqm_enable_txq()`, and many static DQA helpers for queue sharing, redirection, inactivity cleanup, and SCD reconfiguration.
- Aggregation APIs include `iwl_mvm_sta_rx_agg()`, `iwl_mvm_sta_tx_agg_start()`, `iwl_mvm_sta_tx_agg_oper()`, `iwl_mvm_sta_tx_agg_stop()`, `iwl_mvm_sta_tx_agg_flush()`, and `iwl_mvm_sta_tx_agg()`.
- Security APIs include `iwl_mvm_set_sta_key()`, `iwl_mvm_remove_sta_key()`, `iwl_mvm_update_tkip_key()`, and static helpers for ADD_STA_KEY and MGMT_MCAST_KEY commands.
- Internal station APIs include AUX, sniffer, broadcast, and multicast station allocation/add/remove helpers.
- Core state comes from `struct iwl_mvm_sta`, `struct iwl_mvm_tid_data`, queue metadata in `mvm->queue_info`/`mvm->tvqm_info`, `mvm->fw_id_to_mac_id`, `mvm->baid_map`, and firmware command structs such as `iwl_mvm_add_sta_cmd`, `iwl_mvm_rm_sta_cmd`, `iwl_scd_txq_cfg_cmd`, and key command variants.

## Control flow
- Add flow: `iwl_mvm_add_sta()` chooses or reuses a station ID, initializes driver-private station data with `iwl_mvm_sta_init()`, optionally reconstructs queues after hardware restart, sends ADD_STA through `iwl_mvm_sta_send_to_fw()`, updates AP station bookkeeping, then publishes the mac80211 station into `fw_id_to_mac_id` with RCU.
- Remove flow: `iwl_mvm_rm_sta()` marks firmware drain, flushes queued frames, waits for transport queues, clears drain, disables per-TID queues, releases reserved DQA queue state, performs common station deletion bookkeeping, sends REMOVE_STA, and clears the RCU station table slot.
- Legacy DQA queue allocation searches management/data pools, reuses reserved station queues, runs inactivity cleanup, and falls back to queue sharing. Shared queues may disable aggregation and redirect FIFO ownership before becoming usable for a new TID.
- New TX API/TVQM allocation uses `iwl_trans_txq_alloc()` with a station mask built from active links and records the returned queue in per-TID station state.
- RX aggregation starts by allocating BAID/reorder state when needed, sends either ADD_STA BA operations or `RX_BAID_ALLOCATION_CONFIG_CMD`, publishes BAID data under RCU, and tears it down by synchronizing RX queues before freeing reorder buffers.
- TX aggregation tracks the local `iwl_mvm_agg_state` state machine, reserves or reuses queues, updates firmware's disabled-TID bitmap, and adjusts rate-scaling aggregation limits.
- Key setup selects pairwise/multicast station IDs, allocates firmware key slots, formats cipher-specific key material and PN counters, handles IGTK/BIGTK through `MGMT_MCAST_KEY`, and handles WEP's dual pairwise/multicast programming.
- AP power-save helpers send ADD_STA modify commands for wake, sleep TX count, EOSP notification, and disable-TX transitions.

## Dependencies
- Depends heavily on mac80211 station/VIF/key/TXQ structures and callbacks.
- Uses firmware capability/API checks to choose command formats and behavior: new TX API, new RX API, station type API, TKIP MIC key API, BAID ML support, TLC offload, and MLD mode gates.
- Uses iwlwifi transport queue primitives (`iwl_trans_txq_alloc/free`, `iwl_trans_txq_enable_cfg`, queue empty waits), firmware command helpers, RCU, spinlocks, mutex locking, timers, and workqueues.
- Interacts with rate scaling (`rs.h`), channel switching, TDLS state, thermal TX protection, AP power save, and security key ownership.

## Integration points
- Called from the MVM mac80211 station state path through function pointers declared in `sta.h`.
- Feeds the transmit path by allocating TXQs on demand and marking `IWL_MVM_TXQ_STATE_READY` before deferred frames are transmitted.
- Consumed by RX reorder handling through BAID state and internal RX queue synchronization.
- Used by interface setup/teardown paths that need AUX, sniffer, broadcast, multicast, P2P, AP, or IBSS internal stations.
- Supports time-event/channel-switch code through `iwl_mvm_csa_client_absent()` and `iwl_mvm_cancel_channel_switch()`.
- Provides key-management services for mac80211 set/remove/update key operations.

## Risks
- The station table is RCU-protected while queue and TID state mix mutex and spinlock protection; ordering mistakes can expose stale station pointers or queue IDs.
- Legacy DQA queue sharing requires careful aggregation disable/re-enable and FIFO redirection. Reusing a queue before the TX path has stopped can corrupt transmit ownership.
- Hardware restart paths intentionally reuse station IDs and rebuild queues; partial failures leave queues invalidated for later recovery rather than cleanly failing the full reconfigure.
- Firmware API version branching creates several command layouts for station, key, BAID, and queue operations.
- Some helpers tolerate missing stations during reset or removal, but WARN paths indicate cases that should be rare and may hide real teardown ordering bugs.
- Security key slot tracking is global and must stay in sync with firmware responses, especially across restart, D3, WEP duplication, and IGTK removal.

## Test/build signals
- Build coverage comes from compiling the iwlwifi MVM driver with the relevant firmware API structures and configuration combinations.
- Runtime signals include ADD_STA/REMOVE_STA status, queue allocation failures, TX queue empty waits, BAID allocation status, key command status, and WARN_ON diagnostics.
- Aggregation behavior is indirectly tested by mac80211 AMPDU start/stop flows and RX reorder delivery.
- KUnit coverage in the listed `mvm/tests` directory does not directly exercise this station logic, but `tests/hcmd.c` validates sorted firmware command name tables used by MVM diagnostics.
