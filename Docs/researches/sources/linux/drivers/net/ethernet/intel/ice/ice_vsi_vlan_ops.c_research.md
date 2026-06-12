# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.c

## Purpose
`ice_vsi_vlan_ops.c` provides the top-level VLAN operation table dispatcher for all VSI types. It initializes inner and outer VLAN ops to safe unsupported handlers, then installs PF, VF, or SF-specific implementations based on `vsi->type`.

## Important APIs/Data Structures
The key exported APIs are `ice_vsi_init_vlan_ops` and `ice_get_compat_vsi_vlan_ops`. Internal unsupported functions return `-EOPNOTSUPP` for all VLAN operations and populate `ops_unsupported`, a complete `struct ice_vsi_vlan_ops` instance.

## Control Flow
`ice_vsi_init_vlan_ops` first copies unsupported ops into both `vsi->outer_vlan_ops` and `vsi->inner_vlan_ops`. It then switches on `vsi->type`: PF VSIs call `ice_pf_vsi_init_vlan_ops`, VF VSIs call `ice_vf_vsi_init_vlan_ops`, SF VSIs call `ice_sf_vsi_init_vlan_ops`, and other types keep unsupported ops. `ice_get_compat_vsi_vlan_ops` returns outer ops when DVM is enabled and inner ops when SVM is enabled.

## Dependencies
The file includes PF, VF, and SF VLAN op headers, plus `ice_lib.h` and `ice.h`. It depends on `ice_is_dvm_ena` through `ice_get_compat_vsi_vlan_ops`, and on each VSI type-specific initializer to fill supported functions.

## Integration Points
VSI setup in `ice_lib.c` initializes VLAN ops through this dispatcher. Reset replay, spoof-check, and virtchnl VLAN handlers use `ice_get_compat_vsi_vlan_ops` when the caller needs a backward-compatible single op set without directly choosing inner or outer tags.

## Risks
Adding a new operation to `struct ice_vsi_vlan_ops` requires updating `ops_unsupported`; otherwise uninitialized function pointers could appear. Adding a new VSI type that supports VLANs requires a new switch case. Compatibility selection hides the distinction between inner and outer ops, so direct callers must understand whether the operation is meaningful in DVM.

## Test/Build Signals
Build should catch missing type-specific initializers. Runtime validation should verify unsupported VSI types return `-EOPNOTSUPP`, PF/VF/SF VSIs install expected ops, and `ice_get_compat_vsi_vlan_ops` switches from inner to outer when DVM is enabled.
