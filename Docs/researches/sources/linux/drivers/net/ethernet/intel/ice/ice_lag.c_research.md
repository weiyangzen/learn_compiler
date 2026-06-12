# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_lag.c

## Purpose
`ice_lag.c` implements ICE link aggregation support, especially shared SR-IOV resources across a two-port bond. It listens to netdevice bonding events, tracks primary/backup or active-active bond state, configures switch rules and shared SWIDs, moves VF scheduler nodes/queues between ports on failover, handles reset rebuilds, and disables RDMA while an interface is in a bond.

## Important APIs/Data Structures
- Public lifecycle and helpers: `ice_init_lag()`, `ice_deinit_lag()`, `ice_lag_rebuild()`, `ice_lag_is_switchdev_running()`, `ice_lag_move_vf_nodes_cfg()`, `ice_lag_prepare_vf_reset()`, `ice_lag_complete_vf_reset()`, and `ice_lag_aa_failover()`.
- `struct ice_lag` stores PF/netdev pointers, notifier block, bond role/mode/state, primary/secondary lports, active port, queue-home table, placeholder secondary VF VSIs, recipe IDs, rule IDs, and filter state.
- `struct ice_lag_work` snapshots netdev notifier information and a bond-member list for deferred workqueue processing.
- Switch-rule helpers include `ice_lag_cfg_fltr()`, `ice_lag_cfg_dflt_fltr()`, `ice_lag_cfg_drop_fltr()`, and `ice_lag_cfg_lp_fltr()`.
- Scheduler movement helpers include `ice_lag_move_vf_node_tc()`, `ice_lag_reclaim_vf_tc()`, `ice_lag_aa_move_vf_qs()`, and reset-sync variants.
- SWID/prune-list helpers include `ice_lag_primary_swid()`, `ice_lag_set_swid()`, `ice_lag_add_prune_list()`, and `ice_lag_del_prune_list()`.

## Control Flow
1. `ice_init_lag()` checks NVM/package feature support, allocates `pf->lag`, records the main netdev, registers a netdevice notifier, creates switch recipes for PF/lport/active-active matching, and maps those recipes to profiles using default lookup recipe bits.
2. `ice_lag_event_handler()` filters netdevice events to ICE bonding devices, snapshots notifier data and bond membership under RCU, and queues `ice_lag_process_event()` on `ice_lag_wq`.
3. `ice_lag_process_event()` holds `pf->lag_mutex`, installs the work item's netdev list, and dispatches by event type:
   - `NETDEV_CHANGEUPPER`: monitor unlink/failover needs, configure SWIDs/prune lists/control filters, link/unlink state, and RDMA capability.
   - `NETDEV_BONDING_INFO`: validate compatibility, configure PF/drop/lport filters, update active/backup or active-active queue placement, and update role information.
   - `NETDEV_UNREGISTER`: reclaim nodes and unwind SWID/prune state.
4. Active-backup mode tracks a single `active_port`; when the active port changes, VF scheduler nodes and queue port configuration move between primary and secondary lports.
5. Active-active mode creates placeholder VF VSIs on the secondary PF, tracks each VF queue's home in `q_home`, and splits or consolidates queues depending on port up/down state.
6. `ice_lag_rebuild()` restores SWID/filter state after reset and, if the active port is a secondary interface, moves VF nodes back to the proper destination outside normal netdev-event context.

## Dependencies
- Linux bonding/netdevice notifier APIs, RCU bond-member iteration, workqueues, and netdev master lookup.
- ICE switch recipe/rule AdminQ operations: `ice_alloc_recipe()`, `ice_aq_add_recipe()`, `ice_aq_sw_rules()`, `ice_aq_get_recipe_to_profile()`, and `ice_aq_map_recipe_to_profile()`.
- ICE scheduler operations: `ice_get_lan_q_ctx()`, `ice_aq_cfg_lan_txq()`, `ice_sched_suspend_resume_elems()`, `ice_sched_get_tc_node()`, `ice_sched_get_agg_node()`, `ice_sched_get_free_vsi_parent()`, `ice_sched_add_nodes_to_layer()`, `ice_aq_move_sched_elems()`, and `ice_sched_update_parent()`.
- ICE switchdev/eswitch representor state, VSI setup/release, VF iteration, DCB configuration, RDMA capability toggles, and feature-support flags.
- Firmware/package capabilities for `roce_lag`, `sriov_lag`, `sriov_aa_lag`, and lport metadata extraction.

## Integration Points
- Stored on `pf->lag` and protected by `pf->lag_mutex` for event/rebuild/reset operations.
- Relies on `ice_lag_wq` to avoid doing hardware operations directly in netdevice notifier context.
- Integrates with switchdev representors by updating representor lower-dev targets and calling `netif_keep_dst()`.
- Integrates with SR-IOV by moving VF VSI scheduler nodes/queues and creating placeholder secondary VF VSIs in active-active mode.
- Integrates with RDMA by clearing RDMA capability on bond link and restoring it on unlink.
- Reset paths call `ice_lag_prepare_vf_reset()`, `ice_lag_complete_vf_reset()`, and `ice_lag_rebuild()` to preserve queue placement.

## Risks
- The implementation assumes only two ICE netdevs on the same device for SR-IOV LAG; compatibility checks disable support when membership, device, DCB, or LLDP conditions do not match.
- Scheduler node movement is stateful and touches both firmware and software tree structures; partial failures can leave queue placement inconsistent.
- Active-active queue moves manually edit scheduler parent/child/sibling links after firmware queue reconfiguration, which is sensitive to tree invariants.
- Work items carry snapshots of netdev lists; event ordering and reset rebuilds rely on `lag_mutex` to avoid stale state.
- Error handling often logs warnings and continues, so failover may degrade without hard failure propagation.
- `ice_deinit_lag()` frees PF and lport recipes but does not visibly free `act_act_recipe`, which is worth auditing against broader resource cleanup expectations.
- `ice_lag_rebuild()` calls `ice_lag_destroy_netdev_list(lag, &ndlist)` even when `lag->primary` avoided local `ndlist` initialization, a subtle path that should be checked in context.

## Test/Build Signals
- Build requires bonding, switchdev/eswitch, SR-IOV, scheduler, and AdminQ symbols used by ICE.
- Functional tests need two ICE ports on the same device, switchdev mode, VFs, active-backup and active-active bonds, link up/down transitions, bond member add/remove, unregister, PF reset/CORER rebuild, and RDMA-capability interactions.
- Useful signals are netdev info/warn logs for shared SR-IOV resources, VF LAG disabled reasons, SWID/prune-list errors, queue move/reclaim warnings, and successful restoration after reset.
