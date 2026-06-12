# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/sta.h

## Purpose
`sta.h` defines the station-management contract for iwlwifi MVM. It documents DQA queue allocation, station-table locking, internal stations, restart behavior, AP power-save handling, aggregation state, per-TID data, per-station private data, and the public prototypes used by station lifecycle, queues, aggregation, keys, and MLD wrappers.

## Important APIs/data structures
- `enum iwl_mvm_agg_state` models TX BA setup/teardown states: off, queued, starting, on, and waiting for an empty hardware queue before ADDBA.
- `struct iwl_mvm_tid_data` stores per-TID sequence numbers, reclaim tracking, aggregation state, queue ID, SSN, rate/color data, A-MSDU policy, and throughput counters.
- `struct iwl_mvm_link_sta` stores firmware station ID and rate-scaling data for one link.
- `struct iwl_mvm_sta` is the driver-private mac80211 station payload, including TID state, queue masks, station type/state, AP power-save flags, BAID mapping, duplicate-detection data, key PN data, thermal protection state, default link, and per-link pointers.
- `struct iwl_mvm_int_sta` represents firmware-only stations such as AUX, sniffer, broadcast, and multicast stations.
- `struct iwl_mvm_sta_state_ops` abstracts add/update/remove/mac-context callbacks so common station-state code can dispatch between non-MLD and MLD implementations.
- Public prototypes expose station lifecycle, queue management, AMPDU, key management, internal station management, AP power-save, channel switch, and MLD station operations.

## Control flow
- The header describes the expected station lifecycle: mac80211 allocates an `ieee80211_sta`, MVM stores `struct iwl_mvm_sta` in `drv_priv`, the firmware station table is updated with ADD_STA/REMOVE_STA, and `fw_id_to_mac_id` maps firmware IDs back to mac80211 stations.
- DQA flow reserves at least one data queue for a station, allocates RA/TID queues on demand, defers TX until the worker allocates a queue, shares queues when the data pool is exhausted, and releases queues when stations are removed or TIDs become inactive.
- Aggregation flow uses `iwl_mvm_tid_data` state to coordinate mac80211 BA setup/teardown with firmware queue allocation and reclaim progress.
- Restart flow keeps station IDs and reinitializes driver-private station data without assuming mac80211 zeroed it.
- Power-save flow coordinates sleeping stations, trigger-driven frame release, EOSP notifications, and firmware ADD_STA sleep-count updates.

## Dependencies
- Includes Linux spinlock/wait primitives, mac80211 types, iwlwifi transport constants, firmware API constants, and rate-scaling types.
- The declarations depend on broader MVM definitions for `struct iwl_mvm`, `struct iwl_mvm_vif`, link station data, and firmware command constants.
- MLD declarations are present even though their implementations live outside the listed files.

## Integration points
- Included by `sta.c` and other MVM modules that need station private data or station-management helpers.
- The public prototypes are used by mac80211 operation implementations, TX/RX paths, security paths, thermal throttling, TDLS, time-event/CSA code, and restart flows.
- Inline `iwl_mvm_sta_from_mac80211()` is the canonical conversion from mac80211 station to MVM station state.
- `iwl_mvm_sta_state_ops` connects the common station state machine to implementation-specific non-MLD/MLD callbacks.

## Risks
- The header is a shared contract: changing structure layout, locking expectations, or public prototypes has broad impact across MVM.
- `struct iwl_mvm_sta` embeds fields used from sleepable context, TX softirq, RX response handling, and workqueues; new fields must use the existing mutex/RCU/spinlock discipline.
- The DQA and station-table comments are normative for correctness. Implementations that bypass the documented queue and RCU rules can race with TX or reclaim paths.
- MLD and non-MLD APIs coexist, so additions must avoid assuming that `deflink` is always the only active link.

## Test/build signals
- Build breaks in this header surface broadly because many MVM files include it.
- Runtime validation is mainly through station add/remove, TX queue allocation, aggregation, AP power-save, and restart behavior.
- Lockdep assertions in implementation files enforce several locking assumptions documented here.
