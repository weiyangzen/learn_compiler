# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.h

## Purpose

This header defines the typed Octeon EP network control protocol carried over the raw control mailbox. It provides command enums, request/response payload layouts, offload/link information structures, wait-data storage, and exported control APIs.

## Important APIs and Data Structures

- `OCTEP_CTRL_NET_INVALID_VFID` marks PF-scoped requests.
- Enums define get/set command direction, up/down states, reply status, host-to-firmware commands, and firmware-to-host notification commands.
- `union octep_ctrl_net_req_hdr` and `union octep_ctrl_net_resp_hdr` define shared request/response headers.
- Payload structs cover MTU, MAC address, state, link info, offloads, stats, firmware info, and link notifications.
- `struct octep_ctrl_net_h2f_req` and `struct octep_ctrl_net_h2f_resp` are packed protocol payloads.
- `union octep_ctrl_net_max_data` provides maximum receive buffer storage for any mailbox message payload.
- `struct octep_ctrl_net_wait_data` combines a wait-list node, completion flag, raw mailbox message, and request/response storage.
- Prototypes expose all typed control operations used by common driver and ethtool code.

## Control Flow

The header is declarative. `octep_ctrl_net.c` uses these layouts to build requests, decode responses, and process notifications. Request APIs generally fill `struct octep_ctrl_net_h2f_req`, send it through the mailbox, and decode `struct octep_ctrl_net_h2f_resp`.

## Dependencies

The header includes `octep_cp_version.h` and relies on common Octeon EP types such as `struct octep_device`, `struct octep_iface_rx_stats`, `struct octep_iface_tx_stats`, `struct octep_iface_link_info`, and `struct octep_fw_info` from surrounding driver headers. It also assumes Ethernet address length definitions.

## Integration Points

EtHTool link and stats paths, netdevice configuration paths, firmware notification polling, PF/VF notification forwarding, and driver teardown all use this API boundary. The protocol version macro links this header to command version checks in the implementation.

## Risks

Packed request/response structs are firmware ABI. Field size, order, and alignment changes can break firmware compatibility. Some comments contain naming drift such as `h2t`, but command enum values are the actual ABI. New commands must update enum values, max constants, version arrays, max-data union coverage, and implementation switch logic together.

## Test and Build Signals

Build signals include successful type resolution against common driver headers. Runtime signals include firmware responding with `OCTEP_CTRL_NET_REPLY_OK`, correct MAC/MTU/link/offload state synchronization, and notifications decoding with expected command IDs.
