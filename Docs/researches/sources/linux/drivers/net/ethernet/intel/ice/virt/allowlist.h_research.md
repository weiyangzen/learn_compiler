# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/allowlist.h

## Purpose
`virt/allowlist.h` declares the VF virtchnl opcode allowlist interface. It gives virtchnl dispatch and VF lifecycle code a small API for checking and updating opcode permissions.

## Important APIs/Data Structures
The header declares `ice_vc_is_opcode_allowed`, `ice_vc_set_default_allowlist`, `ice_vc_set_working_allowlist`, and `ice_vc_set_caps_allowlist`. It includes `ice.h` to obtain `struct ice_vf` and virtchnl-related driver state.

## Control Flow
There is no runtime control flow in the header. The implementation's control flow is stage-based: default, working, and capability-derived opcode sets.

## Dependencies
The direct dependency is `ice.h`. The implementation depends on `struct ice_vf`, `vf->opcodes_allowlist`, `vf->driver_caps`, virtchnl opcode constants, and bitmap operations.

## Integration Points
Virtchnl dispatch uses `ice_vc_is_opcode_allowed`. VF init/reset uses `ice_vc_set_default_allowlist`, resource negotiation uses `ice_vc_set_working_allowlist`, and capability negotiation uses `ice_vc_set_caps_allowlist`.

## Risks
Including `ice.h` from a small header increases coupling to the broader driver. Any new virtchnl capability/opcode group must update the implementation or VFs may see inconsistent negotiation versus dispatch behavior.

## Test/Build Signals
Build coverage is tied to SR-IOV/virtchnl code. Runtime signals are correct opcode rejection before authorization and successful dispatch after the relevant lifecycle or capability transition.
