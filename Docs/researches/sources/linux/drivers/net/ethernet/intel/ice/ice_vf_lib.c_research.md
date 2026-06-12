# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_lib.c

## Purpose
`ice_vf_lib.c` provides the core PF-side lifecycle and utility implementation for SR-IOV VFs in the Intel ice driver. It owns VF lookup/reference handling, reset orchestration, queue disable helpers, host configuration replay, VF promiscuous mode helpers, spoof-check programming, control-VSI management for VF Flow Director, and common status translation for virtchnl responses.

## Important APIs/Data Structures
The public APIs include `ice_get_vf_by_id`, `ice_put_vf`, `ice_has_vfs`, `ice_get_num_vfs`, `ice_get_vf_vsi`, `ice_check_vf_ready_for_cfg`, `ice_reset_vf`, `ice_reset_all_vfs`, `ice_set_vf_state_dis`, `ice_vf_set_vsi_promisc`, `ice_vf_clear_vsi_promisc`, `ice_get_vf_ctrl_vsi`, and `ice_vf_update_mac_lldp_num`. The private virtualization-facing APIs include `ice_initialize_vf_entry`, `ice_deinitialize_vf_entry`, `ice_dis_vf_qs`, `ice_err_to_virt_err`, `ice_check_vf_init`, `ice_vsi_apply_spoofchk`, `ice_is_vf_trusted`, `ice_vf_has_no_qs_ena`, `ice_is_vf_link_up`, and VF VSI/control-VSI setup/release helpers. Central state lives in `struct ice_vf`, `struct ice_vsi`, `struct ice_pf`, `vf->vf_states`, `vf->txq_ena`, `vf->rxq_ena`, and callback table `vf->vf_ops`.

## Control Flow
VF table access is RCU-protected and refcounted: `ice_get_vf_by_id` takes a `kref` if the VF is still live, and `ice_put_vf` eventually calls `ice_release_vf`. Reset flow starts by optionally notifying the VF, locking `vf->cfg_lock` when requested, coordinating LAG, marking the VF disabled, triggering hardware reset through `vf_ops`, disabling queues, waiting for reset completion, clearing caps and allowlist state, tearing down FDIR/control-VSI state, reconfiguring or rebuilding the LAN VSI, replaying host MAC/VLAN/rate/spoof/trust config, and re-enabling initialized state. `ice_reset_all_vfs` batches hardware reset triggers and rebuilds every VF under the PF VF table lock.

## Dependencies
This file depends on `ice_vf_lib_private.h`, `ice.h`, `ice_lib.h`, `ice_fltr.h`, and `virt/allowlist.h`. It calls into VSI allocation/configuration, switch filter programming, LAG reset coordination, eswitch attach/detach, VF mailbox limit handling, Flow Director initialization/exit, VLAN ops, and scheduler bandwidth helpers.

## Integration Points
It is the shared implementation behind declarations in `ice_vf_lib.h` and `ice_vf_lib_private.h`. Virtchnl handlers rely on `ice_check_vf_init`, `ice_err_to_virt_err`, `ice_dis_vf_qs`, `ice_is_vf_link_up`, and `ice_vsi_apply_spoofchk`. VF reset paths integrate with `virt/allowlist.c` to restore only default opcodes after reset and with `virt/fdir.c` to destroy/reinitialize VF FDIR state. VLAN integration goes through `ice_get_compat_vsi_vlan_ops`, `ice_vsi_add_vlan_zero`, and port VLAN replay.

## Risks
Reset code spans hardware state, PF bookkeeping, VF driver behavior, LAG, eswitch, and control VSI ownership, so partial failures can leave a VF disabled or with stale host policy. Lock ordering is important: VF table lock, VF config lock, and PF LAG mutex are all used. Promiscuous mode differs for true promiscuous versus default-VSI use, and VLAN-aware masks must match active VLAN mode. Reference leaks are possible if callers forget `ice_put_vf` after `ice_get_vf_by_id`.

## Test/Build Signals
This file builds only with `CONFIG_PCI_IOV` through the ice SR-IOV object list. Useful validation signals include VF creation/removal, VF reset and VFLR, PF reset with active VFs, port VLAN persistence across reset, spoof-check toggling, LLDP MAC count changes, promiscuous mode enable/disable, and FDIR control-VSI teardown during reset.
