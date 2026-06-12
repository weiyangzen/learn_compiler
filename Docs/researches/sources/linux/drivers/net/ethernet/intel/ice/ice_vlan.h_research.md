# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vlan.h

## Purpose
`ice_vlan.h` defines the driver's compact VLAN value object used by VSI and VF VLAN code. It provides a common representation for TPID, VID, and priority so callers can pass VLAN identity and port VLAN policy through a single typed structure.

## Important APIs/Data Structures
`struct ice_vlan` contains `u16 tpid`, `u16 vid`, and `u8 prio`. The `ICE_VLAN(tpid, vid, prio)` macro creates a compound literal of that structure.

## Control Flow
This header has no runtime control flow. It supplies data definitions consumed by VLAN filter add/delete, VLAN offload setup, and VF port VLAN helpers.

## Dependencies
It includes Linux integer types and `ice_type.h`. The structure values are interpreted by `ice_vsi_vlan_lib.c`, VF VLAN ops, and reset-time host VLAN replay in `ice_vf_lib.c`.

## Integration Points
`struct ice_vf` embeds `port_vlan_info` of this type. `ice_vsi_add_vlan`, `ice_vsi_del_vlan`, `ice_vsi_set_inner_port_vlan`, and `ice_vsi_set_outer_port_vlan` all accept `struct ice_vlan *`. The macro is useful for constructing temporary VLAN descriptors at call sites.

## Risks
The structure stores TPID/VID/priority but not validation status. Callers must rely on library validation to reject invalid TPIDs or priorities. Because VID zero can be meaningful for untagged/default filters, code must not treat all zero fields and VLAN 0 filter behavior interchangeably without checking context.

## Test/Build Signals
Any build using VLAN support includes this header. Behavioral signals include correct add/delete of VLAN 0, 802.1Q, 802.1ad, and QinQ TPIDs, and correct VF port VLAN ID/priority replay after reset.
