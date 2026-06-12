# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.h

## Purpose
`ice_vsi_vlan_lib.h` declares the generic VSI VLAN helper API and a small cache structure used when port VLAN programming temporarily overwrites VLAN-related VSI context fields.

## Important APIs/Data Structures
`struct ice_vsi_vlan_info` stores `sw_flags2`, `inner_vlan_flags`, and `outer_vlan_flags`. Declared APIs cover VLAN filter add/delete, inner stripping/insertion, inner port VLAN set/clear, Rx/Tx VLAN filtering, outer stripping/insertion, outer port VLAN set/clear, and generic port VLAN clearing.

## Control Flow
The header has no runtime control flow. Its declarations are installed into type-specific `struct ice_vsi_vlan_ops` tables and called by VLAN and VF reset paths.

## Dependencies
It includes Linux types and `ice_vlan.h`, and forward-declares `struct ice_vsi`. The implementation depends on VSI context Admin Queue updates, switch filters, VLAN mode, and PF/VF policy.

## Integration Points
`ice_vsi_vlan_ops.c` and `ice_vf_vsi_vlan_ops.c` use these functions to populate operation tables. `ice_vf_lib.c` calls `ice_vsi_clear_port_vlan` during VF host VLAN replay. Virtchnl VLAN handlers indirectly reach these APIs through the selected ops.

## Risks
The APIs expose low-level operations with policy implications. Callers should normally go through `struct ice_vsi_vlan_ops` so SVM/DVM, VF, PF, SF, and port VLAN rules are respected. Direct calls can bypass op-table policy and produce behavior that is invalid for a VSI type.

## Test/Build Signals
Compile coverage should include all VSI type-specific VLAN op files. Runtime signals include successful use through op tables for PF, VF, and SF VSIs, and correct restore behavior after setting and clearing port VLANs.
