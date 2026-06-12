# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_vf.h

## Purpose
VF-facing FM10K mailbox and operation header. It defines VF TLV message IDs, MAC/VLAN and lport-state attribute IDs, handler macros, public VF message handlers, attribute table externs, and the exported `fm10k_vf_info` descriptor.

## Important APIs/Data Structures
- `enum fm10k_vf_tlv_msg_id` names test, MSI-X, MAC/VLAN, and lport-state messages.
- `enum fm10k_tlv_mac_vlan_attr_id` defines VLAN, set flag, MAC, default MAC, and multicast attributes.
- `enum fm10k_tlv_lport_state_attr_id` defines disable, xcast mode, and ready attributes.
- Handler macros `FM10K_VF_MSG_MSIX_HANDLER`, `FM10K_VF_MSG_MAC_VLAN_HANDLER`, and `FM10K_VF_MSG_LPORT_STATE_HANDLER` create TLV message table entries.
- Declares `fm10k_msg_mac_vlan_vf`, `fm10k_msg_lport_state_vf`, and `fm10k_vf_info`.

## Control Flow
- This header has no runtime flow. It defines the mailbox ABI used by a VF to request services from the PF and by the PF to notify a VF of default MAC/VLAN or lport readiness.
- Handler macros connect message IDs to attribute schemas for the TLV parser.

## Dependencies
- Includes `fm10k_type.h` for shared hardware, mailbox, and error types.
- Includes `fm10k_common.h` for common FM10K declarations.
- Depends on TLV structures/macros from the included type/common graph.

## Integration Points
- Used by `fm10k_vf.c` for VF implementation and by `fm10k_pf.c` for PF-side handling of VF messages.
- `FM10K_VF_MSG_MSIX_HANDLER` intentionally uses no attribute schema because MSI-X update is a bare notification.
- Exposes `fm10k_vf_info` for device-type selection.

## Risks
- Message and attribute enum changes break PF/VF mailbox compatibility.
- MAC/VLAN attribute IDs are shared by both directions, so changing semantics must be coordinated with PF and VF handlers.
- Handler schemas must remain consistent with which attributes are mandatory in each callback.

## Test/Build Signals
- Compile signals include successful use of handler macros in PF/VF message tables.
- Runtime signals include VF MAC/VLAN messages parsing on both sides and lport-state ready/disable/xcast messages producing expected PF/VF state changes.
