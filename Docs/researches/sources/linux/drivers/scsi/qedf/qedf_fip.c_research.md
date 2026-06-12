# Research: sources/linux/drivers/scsi/qedf/qedf_fip.c

## Purpose

`qedf_fip.c` handles FCoE Initialization Protocol traffic that is specific to the QEDF LL2 path. It builds and sends VLAN discovery requests, processes VLAN responses and Clear Virtual Link notifications, forwards ordinary FIP frames to libfcoe, and supplies the source MAC callback for libfc/libfcoe.

## Important APIs and Data Structures

- `qedf_fcoe_send_vlan_req()` constructs a FIP VLAN request in an skb using `struct fip_vlan`, the adapter MAC, all-FCF multicast MAC, FIP header, MAC descriptor, and WWNN descriptor.
- `qedf_fcoe_process_vlan_resp()` parses VLAN descriptors from a FIP VLAN notification, updates `qedf->vlan_id` through `qedf_set_vlan_id()`, and completes `fipvlan_compl`.
- `qedf_fip_send()` sends libfcoe-generated FIP frames over QED LL2, tagging them with the stored VLAN id.
- `qedf_fip_recv()` filters received FIP frames by destination MAC, handles VLAN responses and CVL locally, and passes all other FIP frames to `fcoe_ctlr_recv()`.
- `qedf_get_src_mac()` returns `qedf->data_src_addr`.

## Control Flow

VLAN discovery allocates an skb, fills Ethernet/FIP/descriptors, checks `QEDF_LINK_UP`, marks the LL2 transmit as FIP discovery, and calls `qed_ops->ll2->start_xmit()`. If allocation, link state, or transmit fails, the skb is freed locally.

Transmit of ordinary FIP frames first requires `QEDF_LL2_STARTED`, then parses the FIP op/subcode for logging, applies the current VLAN tag, optionally dumps the frame, and transmits through LL2.

Receive validates that the Ethernet destination matches the adapter MAC, all-ENode multicast MAC, or current data source address. VLAN notifications are parsed and consumed. CVL frames are parsed descriptor-by-descriptor; if the selected FCF MAC, switch name, and VN identity match, the driver calls `qedf_ctx_soft_reset()` to reset the local FCoE context. Other FIP traffic has the Ethernet header pulled and is delivered to libfcoe.

## Dependencies

The file depends on Linux Ethernet/VLAN helpers, FIP descriptor definitions from FC headers included through `qedf.h`, skb allocation/manipulation APIs, QED LL2 transmit operations, and libfcoe controller receive handling.

## Integration Points

- FIP send/receive callbacks are declared in `qedf.h` for controller setup elsewhere.
- VLAN response handling updates adapter VLAN state through `qedf_set_vlan_id()` and unblocks waiters through `fipvlan_compl`.
- CVL handling integrates with broader adapter reset through `qedf_ctx_soft_reset()`.
- Frame dumps depend on the global `qedf_dump_frames` diagnostic parameter.

## Risks

- Descriptor parsing trusts descriptor lengths from the received frame; malformed `fip_dlen` values could cause parser issues if lower layers have not validated the skb.
- `qedf_fip_recv()` logs `vlan` but does not populate it from skb metadata.
- VLAN request send bypasses libfcoe and therefore must maintain protocol layout exactly.
- CVL handling defaults `fabric_id_valid` to true unless a VN_ID descriptor is present, so CVL frames without VN identity can still reset if FCF identity matches.

## Test/Build Signals

- Runtime signals include successful FIP VLAN discovery, correct VLAN tagging on outgoing FIP frames, ordinary FIP frames reaching libfcoe discovery, and CVL-induced soft reset only for matching selected FCF/VN identity.
- Build signals include FIP descriptor layout compatibility and QED LL2 API availability.
