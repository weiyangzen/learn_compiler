# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mld-sta.c

## Purpose

This file implements MLD station management for the iwlwifi MVM driver. It allocates and frees per-link firmware station ids, sends `STA_CONFIG_CMD` and station removal commands, manages internal broadcast/multicast/sniffer/AUX stations and their TX queues, rebuilds station state after firmware restart, and exposes station disable-TX helpers for AP CSA handling.

It is the station backend used by the MLD mac80211 operations in `mld-mac80211.c` through the common station-state state machine in `mac80211.c`.

## Important APIs and Data Structures

- `iwl_mvm_sta_fw_id_mask()`: returns a firmware station-id bitmask for a mac80211 station. In this snapshot it returns the default-link station id and ignores the link filter.
- `iwl_mvm_mld_add_sta()`, `iwl_mvm_mld_update_sta()`, and `iwl_mvm_mld_rm_sta()`: peer station lifecycle operations used by MLD station-state callbacks.
- `iwl_mvm_mld_add_bcast_sta()`, `iwl_mvm_mld_add_mcast_sta()`, `iwl_mvm_mld_add_snif_sta()`, and `iwl_mvm_mld_add_aux_sta()`: internal station creation for AP/P2P broadcast management, AP multicast data, monitor sniffer, and auxiliary ROC activity.
- `iwl_mvm_mld_rm_bcast_sta()`, `iwl_mvm_mld_rm_mcast_sta()`, `iwl_mvm_mld_rm_snif_sta()`, and `iwl_mvm_mld_rm_aux_sta()`: matching internal station teardown functions.
- `iwl_mvm_mld_cfg_sta()`: builds a firmware station configuration command from a mac80211 station link and VIF link.
- `iwl_mvm_mld_modify_all_sta_disable_tx()`: iterates firmware station mappings to disable or re-enable TX for all peer stations belonging to a VIF.
- Key structures include `struct iwl_sta_cfg_cmd_v2`, `struct iwl_mvm_sta`, `struct iwl_mvm_link_sta`, `struct iwl_mvm_int_sta`, `struct iwl_mvm_vif_link_info`, and RCU arrays `mvm->fw_id_to_mac_id[]` and `mvm->fw_id_to_link_sta[]`.

## Control Flow

Firmware station commands are sent by `iwl_mvm_mld_send_sta_cmd()`, which chooses command length based on `STA_CONFIG_CMD` version. Internal station add starts with `iwl_mvm_mld_add_int_sta()`: allocate a driver internal station id, send either `AUX_STA_CMD` or `STA_CONFIG_CMD`, then enable a TVQM TX queue. If queue allocation fails, the station is removed from firmware and deallocated locally.

Broadcast, multicast, sniffer, and AUX add functions select the right station type, link id or LMAC id, queue pointer, TID, address, and watchdog timeout. Removal flushes queues when requested, optionally sends `SCD_QUEUE_CONFIG_CMD` remove if required by the firmware, frees the transport TX queue, removes the firmware station, and deallocates local station state.

Peer station add in `iwl_mvm_mld_add_sta()` allocates all active station links unless the driver is in hardware restart, initializes station state, calls `iwl_mvm_mld_update_sta()`, then sends one station config command per active link. For station-mode VIFs, non-TDLS peer links become AP station ids in the matching VIF link. On partial failure, already-added firmware stations are removed and all allocated station links are freed.

`iwl_mvm_mld_update_sta()` iterates active station links and sends `iwl_mvm_mld_cfg_sta()` for each. The config command encodes firmware link id, MLD and link peer addresses, association id, MFP state, MIMO/SMPS state, A-MPDU density and size, U-APSD fields, HE trigger random allocation, PPE packet extension, HTC flags, and ACK support.

Peer station removal flushes all active link station ids, waits for station queues to empty, disables all TX queues recorded in `mvm_sta->tid_data[]` and mac80211 TXQ private data, calls `iwl_mvm_sta_del()`, removes each firmware station id, and frees each MLD station link mapping.

Restart handling uses `iwl_mvm_alloc_sta_after_restart()` to send station configuration for active links with existing ids, restore firmware id mappings, and reallocate queues after restart.

## Dependencies

This file includes `mvm.h`, `time-sync.h`, and `sta.h`. It depends on mac80211 station/VIF/link iteration helpers, MVM station allocation/deallocation helpers, TVQM queue allocation, transport TXQ freeing, firmware capability checks, firmware command sending, HE/SMPS/UAPSD/A-MPDU helper functions, packet extension helpers from `mac80211.c`, and shared station deletion/flush/wait logic.

## Integration Points

- Called by `mld-mac80211.c` for station state transitions, AP/IBSS internal station setup, monitor setup, ROC AUX setup, and CSA TX blocking.
- Used by `mld-key.c` through `iwl_mvm_sta_fw_id_mask()` to map keys to firmware station masks.
- Updates the global firmware station id mappings consumed by RX/TX, station removal, key removal, statistics, and notification paths.
- Internal station queue ids are stored in per-link VIF state (`mgmt_queue`, `cab_queue`, broadcast/multicast station ids) or global MVM state (`aux_queue`, `snif_queue`, `p2p_dev_queue`).

## Risks

- Per-link station ids must stay consistent across `mvm_sta->link[]`, `mvm->fw_id_to_mac_id[]`, `mvm->fw_id_to_link_sta[]`, and VIF AP station ids. Partial add and restart recovery are especially sensitive.
- `iwl_mvm_sta_fw_id_mask()` currently returns only `mvmsta->deflink.sta_id` and ignores `filter_link_id`; that is a major integration assumption for key installation in multi-link scenarios.
- Queue removal order matters: station removal may require firmware queue removal before freeing transport queues, and peer station removal waits for queues to empty before deallocating station state.
- Internal station add depends on valid `fw_link_id` for normal link-bound stations and uses the same parameter position for LMAC id when adding AUX stations.
- The source text includes visible duplicated/mismatched fragments in this snapshot, including an extra brace after `iwl_mvm_mld_add_bcast_sta()` and a duplicated `lockdep_is_held()` line in station-link cleanup. These should be treated as build-blocking signals unless absent in the actual compiled tree.

## Test and Build Signals

- Build should compile this file with the MLD station API and TVQM/new station APIs enabled, catching the visible brace/duplication issues in the snapshot.
- Station lifecycle tests should cover add, update, remove, partial add failure, hardware restart reconstruction, TDLS station rejection/handling through common state logic, and AP station id assignment.
- Internal station tests should cover AP/IBSS broadcast and multicast stations, P2P device broadcast station, monitor sniffer station, AUX ROC station, queue allocation failure cleanup, and removal with and without flushing.
- Multi-link tests should exercise multiple active links, link allocation/freeing, firmware id masks, and station config updates after HE/SMPS/UAPSD capability changes.
- Runtime signals include invalid station id errors, failed `STA_CONFIG_CMD`, failed station removal, failed queue disable/remove, invalid link warnings, and CSA disable-TX command failures.
