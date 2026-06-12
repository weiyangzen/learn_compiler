# Research: sources/linux/include/net/bluetooth/hci_mon.h

## Purpose

This header defines the Bluetooth HCI monitor packet framing used to expose controller lifecycle events and HCI traffic to monitor sockets or tracing consumers.

## Important APIs/Data Structures

`struct hci_mon_hdr` contains monitor opcode, controller index, and payload length; `HCI_MON_HDR_SIZE` is 6. Monitor opcodes cover index add/remove/open/close/info, command and event packets, ACL/SCO/ISO TX/RX packets, vendor diagnostics, system notes, user logging, control channel open/close/command/event, and HCI driver TX/RX packets. `struct hci_mon_new_index` reports type, bus, bdaddr, and device name; `struct hci_mon_index_info` reports bdaddr and manufacturer.

## Control Flow

HCI core or monitor paths wrap lifecycle notifications or packet copies in `hci_mon_hdr`, set the opcode and index, attach the matching payload, and deliver it to monitor listeners. Consumers parse the fixed header first, then use the opcode to interpret the payload.

## Dependencies

The header relies on Bluetooth address type definitions, little-endian integer types, packed layout, and nonstring annotation for the short device name.

## Integration Points

`hci_core.h` exposes `hci_send_to_monitor` and monitor control event helpers that use these formats. HCI sockets with monitor channel semantics consume the stream. Driver command packets integrate through the driver TX/RX monitor opcodes.

## Risks

The header is a wire ABI for monitor consumers, so opcode changes or payload size mismatches can break tools. The device name is a fixed 8-byte nonstring field and must not be treated as NUL-terminated unless copied safely. Length fields must be validated by consumers.

## Test/Build Signals

Build signals include HCI monitor socket support. Runtime signals include monitor streams for controller registration/removal, raw command/event/ACL/SCO/ISO traffic, control events, vendor diagnostics, and driver command traffic.
