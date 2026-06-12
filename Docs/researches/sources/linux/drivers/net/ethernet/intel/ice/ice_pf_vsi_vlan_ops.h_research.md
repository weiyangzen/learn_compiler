# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.h

## Purpose

`ice_pf_vsi_vlan_ops.h` declares the PF VSI VLAN operation initializer used to set up mode-appropriate VLAN callbacks for an ice VSI.

## Important APIs/Data Structures

- Forward declares `struct ice_vsi`.
- Declares `void ice_pf_vsi_init_vlan_ops(struct ice_vsi *vsi);`.
- Includes `ice_vsi_vlan_ops.h` so callers share the VLAN operation type context.

## Control Flow

This header has no executable control flow. It exposes the initializer implemented in `ice_pf_vsi_vlan_ops.c`.

## Dependencies

- Depends on include guards and `ice_vsi_vlan_ops.h`.
- The implementation depends on the full `struct ice_vsi` definition and VLAN helper callbacks, but this header only needs a forward declaration.

## Integration Points

- Included by PF VSI setup code that needs to initialize VLAN callback tables.
- Separates PF-specific VLAN operation selection from generic VLAN operation declarations.

## Risks

- Minimal header risk. The main concern is include-order drift if callers require the full `struct ice_vsi` definition before invoking the function.
- The declaration exposes no return value, so initialization failures cannot be reported through this API.

## Test/Build Signals

- Build coverage should verify the declaration matches the implementation signature.
- Include hygiene tests should ensure users can include this header without requiring unrelated heavy headers.
