# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.h

## Purpose
`ice_vf_vsi_vlan_ops.h` declares the VF-specific VLAN operation setup API. It separates VF VLAN behavior from generic VSI VLAN dispatch while allowing non-SR-IOV builds to compile through stubs.

## Important APIs/Data Structures
The header declares `ice_vf_vsi_cfg_dvm_legacy_vlan_mode` and `ice_vf_vsi_cfg_svm_legacy_vlan_mode` unconditionally. Under `CONFIG_PCI_IOV`, it also declares `ice_vf_vsi_init_vlan_ops`, `ice_vf_vsi_enable_port_vlan`, and `ice_vf_vsi_disable_port_vlan`; otherwise, those are empty inline functions. It includes `ice_vsi_vlan_ops.h` and forward-declares `struct ice_vsi`.

## Control Flow
There is no runtime control flow in the header. Compile-time selection determines whether callers get actual SR-IOV VF VLAN support or no-op helpers.

## Dependencies
The header depends on the generic VLAN ops structure and VSI type declarations from the VLAN ops layer. Implementations depend on VF state, DVM/SVM mode, and generic VLAN library functions.

## Integration Points
`ice_vsi_vlan_ops.c` calls `ice_vf_vsi_init_vlan_ops` when initializing an `ICE_VSI_VF`. SR-IOV and virtchnl VLAN handling code can use the port VLAN enable/disable and legacy mode helpers after host or VF capability changes.

## Risks
The include guard closing comment names `_ICE_PF_VSI_VLAN_OPS_H_`, which is only a comment mismatch but can confuse maintenance. Stubs mean code can build without PCI IOV while performing no VLAN operation setup, so behavior must be tested in SR-IOV-enabled builds.

## Test/Build Signals
Compile both `CONFIG_PCI_IOV=y` and `n`. Runtime validation belongs to VF VLAN paths: VF VSI init, port VLAN enable/disable, DVM legacy mode, and SVM legacy mode.
