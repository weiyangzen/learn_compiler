# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.c

## Purpose
`ice_vf_vsi_vlan_ops.c` installs VF-specific VLAN operation tables on VF VSIs. It adapts generic VSI VLAN functions to VF policy, double VLAN mode (DVM), single VLAN mode (SVM), port VLAN enforcement, and legacy VF virtchnl capability negotiation.

## Important APIs/Data Structures
Public functions are `ice_vf_vsi_init_vlan_ops`, `ice_vf_vsi_enable_port_vlan`, `ice_vf_vsi_disable_port_vlan`, `ice_vf_vsi_cfg_dvm_legacy_vlan_mode`, and `ice_vf_vsi_cfg_svm_legacy_vlan_mode`. Internal helpers `ice_port_vlan_on` and `ice_port_vlan_off` rewrite `vsi->inner_vlan_ops` and `vsi->outer_vlan_ops`. No-op helpers are used where operations should succeed without changing hardware.

## Control Flow
Initialization checks `vsi->vf`, selects port-VLAN-on or off behavior based on `ice_vf_is_port_vlan_ena`, then chooses the compatibility VLAN op set based on `ice_is_dvm_ena`. With port VLAN enabled, VLAN add/delete for inner tags may become no-op in DVM, outer port VLAN set/clear functions are installed, and disabling Rx filtering is blocked through no-op success. Without port VLAN, inner offload ops are enabled, DVM also enables outer offload ops, and Rx filtering enable may be no-op when `ICE_FLAG_VF_VLAN_PRUNING` is disabled. Legacy-mode functions disable hardware filtering/offloads so old VFs can do software VLAN handling.

## Dependencies
The file includes `ice_vsi_vlan_ops.h`, `ice_vsi_vlan_lib.h`, `ice_vlan_mode.h`, `ice.h`, `ice_vf_vsi_vlan_ops.h`, and `ice_sriov.h`. It depends on VF state from `vsi->vf`, PF flags, DVM state, and the generic VLAN library functions.

## Integration Points
`ice_vsi_init_vlan_ops` dispatches VF VSIs here. VF reset and host port VLAN changes call enable/disable helpers before applying or removing port VLAN configuration. Virtchnl resource negotiation and VLAN capability paths can call legacy configuration functions after learning VF capability sets.

## Risks
The op table is mutable and policy-heavy: the same caller can get very different behavior depending on DVM, port VLAN, and VF capability mode. A wrong no-op assignment can silently allow or block VLAN filtering. The DVM legacy path assigns outer-strip functions to inner op slots for disabling legacy offloads, which is easy to misread and should be regression-tested.

## Test/Build Signals
Build requires `CONFIG_PCI_IOV` for the real init/port-VLAN helpers. Test DVM and SVM, VFs with and without port VLANs, old `VIRTCHNL_VF_OFFLOAD_VLAN` VFs, VLAN V2-capable VFs, VLAN pruning flag on/off, and reset-time replay of the selected op table.
