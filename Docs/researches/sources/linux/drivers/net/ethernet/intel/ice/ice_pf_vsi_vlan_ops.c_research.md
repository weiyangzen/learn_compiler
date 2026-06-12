# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.c

## Purpose

`ice_pf_vsi_vlan_ops.c` initializes VLAN operation callbacks for PF VSIs. It selects outer VLAN operations when double VLAN mode is enabled and inner VLAN operations when single VLAN mode is active.

## Important APIs/Data Structures

- `ice_pf_vsi_init_vlan_ops(struct ice_vsi *vsi)` is the only function in the file.
- It populates `struct ice_vsi_vlan_ops` callback slots on either `vsi->outer_vlan_ops` or `vsi->inner_vlan_ops`.
- Callback assignments include add/delete VLAN, enable/disable stripping, enable/disable insertion, and enable/disable RX VLAN filtering.

## Control Flow

The function calls `ice_is_dvm_ena(&vsi->back->hw)`. If double VLAN mode is enabled, it targets `vsi->outer_vlan_ops` and wires outer stripping/insertion callbacks. Otherwise it targets `vsi->inner_vlan_ops` and wires inner stripping/insertion callbacks. Add/delete VLAN and RX filtering callbacks are common between both modes.

## Dependencies

- Includes `ice_vsi_vlan_ops.h`, `ice_vsi_vlan_lib.h`, `ice_vlan_mode.h`, `ice.h`, and `ice_pf_vsi_vlan_ops.h`.
- Depends on `struct ice_vsi`, `struct ice_vsi_vlan_ops`, `vsi->back->hw`, and VLAN helper functions such as `ice_vsi_add_vlan()`, `ice_vsi_del_vlan()`, and inner/outer stripping/insertion functions.

## Integration Points

- PF VSI setup calls this initializer so higher-level VLAN code can use mode-appropriate function pointers.
- The DVM/SVM decision integrates with global VLAN mode state through `ice_is_dvm_ena()`.
- Shared RX VLAN filtering callbacks allow both modes to use the same filter toggling implementation.

## Risks

- The function assumes `vsi` and `vsi->back` are valid; it performs no null checks.
- Only one callback table is initialized per call. Code that later reads the inactive inner/outer table must not assume it was populated here.
- Mode changes after initialization require this function or equivalent setup to run again, otherwise callbacks can remain stale.

## Test/Build Signals

- Compile coverage should verify all callback names match the VLAN libraries.
- Unit or integration tests should initialize PF VSIs in both DVM and SVM modes and verify the selected callback table points to the expected inner or outer helpers.
- VLAN add/delete, stripping, insertion, and filtering smoke tests should run through the initialized callbacks rather than direct helper calls.
