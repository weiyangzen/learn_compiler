# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sf_vsi_vlan_ops.h

## Purpose
`ice_sf_vsi_vlan_ops.h` declares the subfunction VSI VLAN operation initializer and provides the include guard for modules that configure SF VSI VLAN behavior.

## Important APIs/Data Structures
- Declares `void ice_sf_vsi_init_vlan_ops(struct ice_vsi *vsi);`.
- Forward declares `struct ice_vsi` for callers that only need the initializer prototype.
- Includes `"ice_vsi_vlan_ops.h"` so VLAN operation types are available where needed.

## Control Flow
- There is no executable control flow in this header. Callers include it and invoke the initializer during SF VSI setup.

## Dependencies
- Depends on ICE VLAN operation declarations and the `struct ice_vsi` type from the wider ICE driver.
- The implementation uses VLAN mode and VLAN library helpers, though those are not directly visible in the header.

## Integration Points
- Included by `ice_sf_vsi_vlan_ops.c` and any VSI initialization code that needs to install SF VLAN callbacks.
- Bridges SF-specific VSI setup to the shared ICE VLAN operations framework.

## Risks
- The header exposes only one initializer, so any caller expecting a complete SF VLAN operation set must know which callbacks the implementation actually fills.
- Forward declaration keeps the header light, but compile units needing fields of `struct ice_vsi` must include fuller ICE headers separately.

## Test/Build Signals
- Compile coverage should catch prototype drift between header and implementation.
- Runtime validation belongs to SF VLAN add/delete tests in both single and double VLAN modes.
