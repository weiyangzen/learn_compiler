# Research: sources/linux/include/net/bluetooth/hci.h

## Purpose

This header defines the Bluetooth Host Controller Interface wire contract. It contains packet size limits, controller events, bus types, quirks, device/socket/controller flags, timeout constants, packet/link/feature/error constants, command opcodes and packed command/return payloads, event payloads, packet headers, and low-level packing helpers.

## Important APIs/Data Structures

The file is dominated by packed protocol structs such as `hci_cp_create_conn`, `hci_cp_le_create_conn`, extended advertising commands, ISO CIG/CIS/BIG commands, channel sounding commands, and event structs for BR/EDR, LE, ISO, and internal stack events. Enums define controller quirks, runtime flags, and socket flags. Packet header structs include command, event, ACL, SCO, ISO, ISO data, and timestamped ISO data headers. Helpers include `hci_event_hdr`, `hci_acl_hdr`, `hci_sco_hdr`, `hci_iso_hdr`, `hci_opcode_pack`, handle/flag packers, ISO flag/data length packers, and `hci_cpu_to_le24`.

## Control Flow

HCI command construction uses opcode constants and packed `hci_cp_*` payload structs, then sends packets with `HCI_COMMAND_HDR_SIZE` framing. Event receive paths inspect `hci_event_hdr`, dispatch on event or LE subevent IDs, and cast payloads to the corresponding packed event struct. ACL/SCO/ISO data paths unpack handles and flags from packet headers. Quirk and feature constants control higher-level initialization and command selection in HCI core.

## Dependencies

The header depends on Bluetooth address definitions from the common Bluetooth header through users, Linux integer/endian types, skbuff data layout, and compiler packed/flexible-array annotations. It is tightly coupled to the Bluetooth core specification's HCI opcode and event layouts.

## Integration Points

HCI core, transport drivers, HCI sockets, monitor sockets, L2CAP, SCO, ISO, management, and vendor extensions use these constants and structs. `hci_core.h` consumes feature, flag, command, event, packet, and helper definitions for runtime controller management.

## Risks

Packed wire structures must exactly match controller protocol layouts; any field ordering, endianness, or flexible-array sizing error can corrupt command/event parsing. Quirk definitions are behavioral switches and must be set before or during allowed registration/setup windows. Some payloads contain variable-length arrays whose lengths are supplied by preceding fields, so bounds checking belongs to consumers. New HCI spec features increase risk of duplicate or inconsistent opcode/event definitions.

## Test/Build Signals

Build signals include Bluetooth core, HCI transports, LE/ISO/channel-sounding capable configurations, and sparse/compiler checks for packed structures. Runtime signals include controller initialization, command complete/status matching, event dispatch, LE advertising/scanning/connection flows, ISO CIG/CIS/BIG setup, monitor capture, and quirk-gated command avoidance.
