# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_vf.c

## Purpose
VF-specific FM10K hardware support. This file implements VF reset/init/stop, mailbox-driven MAC/VLAN and lport state handling, VF requests to the PF for filters and multicast mode, queue stats handling, and the exported `fm10k_vf_info` operation descriptor.

## Important APIs/Data Structures
- Exported VF descriptor `fm10k_vf_info` installs `mac_ops_vf` and `fm10k_get_invariants_vf`.
- Public TLV handlers are `fm10k_msg_mac_vlan_vf()` and `fm10k_msg_lport_state_vf()`.
- Attribute schemas `fm10k_mac_vlan_msg_attr` and `fm10k_lport_state_msg_attr` define VF mailbox payloads.
- Internal operations implement VF stop/reset/init, VLAN updates, unicast/multicast address requests, MSI-X moderation requests, lport enable/disable, xcast mode requests, queue stats updates, and DGLORT map stub handling.

## Control Flow
- `fm10k_get_invariants_vf()` applies generic invariants and initializes the PF/VF mailbox with VF message handlers.
- VF initialization detects available queues by reading PF-owned queue-control sentinels, disables discovered queues, records `max_queues`, and reads default VLAN plus ITR scale from hardware registers prepared by the PF.
- Stop/reset first disable owned queues, restore permanent MAC data and ITR scale into queue base/length registers for the next initialization, then assert and clear `FM10K_VFCTRL_RST`.
- Filter update operations validate VLAN/MAC inputs, enforce permanent-MAC lockdown for unicast requests, encode add/remove through `FM10K_VLAN_CLEAR`, and enqueue `MAC_VLAN` TLVs to the PF.
- Lport and xcast operations clear local DGLORT readiness, send `LPORT_STATE` requests, and update `hw->mac.dglort_map` when the PF replies with `READY`.
- Statistics are limited to VF-owned queue stats through generic queue stats helpers.

## Dependencies
- Includes `fm10k_vf.h`, which brings in `fm10k_type.h`, `fm10k_common.h`, TLV declarations, and VF message IDs.
- Uses `linux/bitfield.h` for `FIELD_GET`.
- Depends on PF mailbox behavior defined in `fm10k_pf.c` for default MAC/VLAN assignment, lport readiness, MSI-X updates, and filter policy enforcement.

## Integration Points
- Selected by device probing for FM10K VFs through `fm10k_vf_info`.
- Talks to the PF exclusively through `hw->mbx.ops.enqueue_tx()` for VLAN/MAC, MSI-X, lport, and multicast-mode requests.
- Uses PF-written queue registers as an initialization side channel for permanent MAC and ITR scale when a mailbox is not yet established.

## Risks
- VF queue discovery relies on inverted register reads and PF ownership markers; incorrect interpretation can expose zero queues or overstate VF resources.
- The permanent-MAC restriction prevents spoofing, but mistakes in validation could reject valid PF-assigned addresses or allow unauthorized unicast filters.
- Lport readiness is represented via DGLORT map values, so state changes must stay synchronized with PF replies.
- DGLORT map configuration is currently a stub after pointer validation; callers expecting real VF-side mapping would get success without hardware programming.
- Mailbox enqueue failures propagate for most operations but `fm10k_update_int_moderator_vf()` ignores the return value.

## Test/Build Signals
- Build signals include `fm10k_vf_info`, `fm10k_mac_vlan_msg_attr`, and `fm10k_lport_state_msg_attr` resolving for VF mailbox setup.
- Runtime signals include successful VF reset/init, nonzero `hw->mac.max_queues`, default MAC/VLAN reception, lport ready notifications, accepted filter requests, and queue stats updates.
- Failure signals include `FM10K_ERR_NO_RESOURCES`, `FM10K_ERR_INVALID_MAC_ADDR`, `FM10K_ERR_PARAM`, and `FM10K_ERR_RESET_FAILED`.
