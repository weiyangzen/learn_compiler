# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/allowlist.c

## Purpose
`virt/allowlist.c` controls which virtchnl opcodes a VF may issue at each point in its lifecycle and for each negotiated capability. It protects PF/VF communication by default-denying unknown or not-yet-authorized operations.

## Important APIs/Data Structures
Public APIs are `ice_vc_is_opcode_allowed`, `ice_vc_set_default_allowlist`, `ice_vc_set_working_allowlist`, and `ice_vc_set_caps_allowlist`. The file defines opcode arrays for default, working, L2, request queues, VLAN, VLAN V2, RSS PF, Rx flex descriptor, advanced RSS, FDIR PF, PTP, and QoS capabilities. `struct allowlist_opcode_info` maps a capability bit index to an opcode array.

## Control Flow
VF creation and reset call `ice_vc_set_default_allowlist`, which clears all bits and allows only version/resource/reset opcodes. After successful resource allocation, `ice_vc_set_working_allowlist` adds queue configuration, IRQ map, enable/disable queues, stats, and event opcodes. After capability negotiation, `ice_vc_set_caps_allowlist` iterates set bits in `vf->driver_caps` and enables opcodes associated with each supported capability. `ice_vc_is_opcode_allowed` rejects opcodes outside `VIRTCHNL_OP_MAX` and otherwise tests `vf->opcodes_allowlist`.

## Dependencies
It includes `allowlist.h`, which includes `ice.h`. It depends on virtchnl opcode and capability constants, Linux bitmap helpers, and `vf->driver_caps`/`vf->opcodes_allowlist`.

## Integration Points
Virtchnl message dispatch checks this allowlist before invoking operation handlers. `ice_vf_lib.c` resets the allowlist during VF initialization and reset. Capability negotiation in the virtchnl resource path determines which opcode groups become allowed.

## Risks
The `BIT_INDEX(caps)` mapping assumes capability constants are single-bit values suitable for `HWEIGHT(caps - 1)`. A new capability requiring new opcodes must be added here or VFs will negotiate a feature but be denied its commands. Conversely, over-broad opcode groups can allow operations before the PF has initialized required state.

## Test/Build Signals
Test VF lifecycle stages: before version negotiation, after resource allocation, and after each capability group. Negative tests should verify unauthorized opcodes are rejected. Add capability regression tests whenever virtchnl opcodes are introduced.
