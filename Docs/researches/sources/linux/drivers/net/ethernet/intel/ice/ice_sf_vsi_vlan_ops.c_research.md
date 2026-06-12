# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sf_vsi_vlan_ops.c

## Purpose
`ice_sf_vsi_vlan_ops.c` initializes VLAN operation callbacks for subfunction VSIs. It selects the correct inner or outer VLAN operation table based on the hardware VLAN mode and installs standard VSI add/delete VLAN handlers.

## Important APIs/Data Structures
- `ice_sf_vsi_init_vlan_ops(struct ice_vsi *vsi)` is the file's only exported function.
- `struct ice_vsi_vlan_ops` is the callback table being modified.
- The selected callbacks are `ice_vsi_add_vlan` and `ice_vsi_del_vlan`.
- The selection is between `vsi->outer_vlan_ops` for Double VLAN Mode and `vsi->inner_vlan_ops` for Single VLAN Mode.

## Control Flow
- The function checks `ice_is_dvm_ena(&vsi->back->hw)`.
- If DVM is enabled, it assigns `vlan_ops` to the outer VLAN operation table; otherwise it uses the inner table.
- It then sets `add_vlan` and `del_vlan` callbacks on the selected table.

## Dependencies
- Includes VLAN operation, VLAN library, VLAN mode, core ICE, and this file's header.
- Depends on `struct ice_vsi`, PF backpointer `vsi->back`, hardware VLAN mode detection, and generic `ice_vsi_add_vlan`/`ice_vsi_del_vlan` helpers.

## Integration Points
- Called during subfunction VSI setup so netdev VLAN add/delete operations can reach the correct VLAN table.
- Integrates with `ice_sf_eth.c` indirectly because the SF netdev uses `ice_vlan_rx_add_vid` and `ice_vlan_rx_kill_vid`, which depend on VSI VLAN ops.
- Shares callback behavior with common VSI VLAN infrastructure rather than implementing SF-specific filter programming.

## Risks
- The function assumes `vsi` and `vsi->back` are valid; no null checks are performed.
- Only add and delete callbacks are initialized here. Other VLAN operations must be initialized elsewhere or intentionally unsupported for SF VSIs.
- Incorrect DVM/SVM detection would install callbacks on the wrong operation table, causing VLAN filter operations to miss the active VLAN domain.

## Test/Build Signals
- Build should verify `struct ice_vsi_vlan_ops` members and callback prototypes match current VLAN library definitions.
- Runtime tests should exercise VLAN add/delete on SF netdevs in both SVM and DVM hardware modes and confirm filters land in the expected inner or outer domain.
