# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.h

## Purpose
`ice_vsi_vlan_ops.h` defines the operation-table interface for VLAN behavior on a VSI. It abstracts VLAN filter, offload, filtering, and port VLAN operations so PF, VF, SF, SVM, and DVM behavior can be selected dynamically.

## Important APIs/Data Structures
`struct ice_vsi_vlan_ops` contains function pointers for add/delete VLAN, enable/disable stripping, enable/disable insertion, enable/disable Rx filtering, enable/disable Tx filtering, set port VLAN, and clear port VLAN. The header declares `ice_vsi_init_vlan_ops` and `ice_get_compat_vsi_vlan_ops`.

## Control Flow
There is no runtime control flow in the header. Implementations assign this structure during VSI initialization and later mutate it for VF port VLAN or legacy mode changes.

## Dependencies
It includes `ice_type.h` and `ice_vsi_vlan_lib.h`, and forward-declares `struct ice_vsi`. The interface depends on `struct ice_vlan` for operations that act on a VLAN identity.

## Integration Points
All VLAN policy-specific files implement or fill this interface. VF reset and virtchnl VLAN paths call through these ops. Generic code can use `ice_get_compat_vsi_vlan_ops` to operate on the currently compatible tag level.

## Risks
Function pointers require complete initialization before use. Mutable op tables are powerful but can obscure behavior; callers should avoid caching a pointer across state changes such as port VLAN enable/disable. New ops require updates to unsupported defaults and all type-specific initializers.

## Test/Build Signals
Compile all VLAN op providers after any interface change. Runtime signals include no NULL function calls, correct `-EOPNOTSUPP` for unsupported operations, and expected op behavior after DVM/SVM and port VLAN transitions.
