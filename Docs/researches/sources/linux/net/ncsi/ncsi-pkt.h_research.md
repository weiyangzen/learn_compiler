# Research: sources/linux/net/ncsi/ncsi-pkt.h

## Purpose

This header defines NC-SI wire packet layouts and protocol constants. It is the serialization/deserialization contract used by command construction, response parsing, and asynchronous event handling.

## Important APIs and Data Structures

The common packet structures are `struct ncsi_pkt_hdr`, `struct ncsi_cmd_pkt_hdr`, `struct ncsi_rsp_pkt_hdr`, and `struct ncsi_aen_pkt_hdr`. Command structures cover base commands plus Select Package, Disable Channel, Reset Channel, AEN Enable, Set Link, VLAN filter/mode, MAC address, broadcast/multicast filters, flow control, and OEM commands.

Response structures cover common responses, OEM variants for Mellanox/Broadcom/Intel, link status, version, capabilities, parameters, controller statistics, NC-SI statistics, pass-through statistics, package status, package UUID, and management-controller MAC addresses. AEN structures cover link state change, configuration required, and host driver status change.

Constants define packet revision, command opcodes, response opcodes, response code/reason values, and AEN types.

## Control Flow

There is no executable control flow in this header. It shapes runtime behavior by telling `ncsi-cmd.c` how to lay out command skbs, telling `ncsi-rsp.c` where to find response fields and checksums, and telling `ncsi-aen.c` where to read AEN payloads.

## Dependencies

The header relies on kernel fixed-width integer and endian types. Some structures use flexible array members for OEM payloads and MAC address lists. The `ncsi_rsp_gcps_pkt` structure is explicitly packed and aligned because it contains many 64-bit and 32-bit wire counters that must match NC-SI packet layout.

## Integration Points

All implementation files in this NC-SI group include this header directly or indirectly. `ncsi-cmd.c` uses command layouts and command constants; `ncsi-rsp.c` uses response layouts, response constants, and OEM payload structs; `ncsi-aen.c` uses AEN layouts and constants; `ncsi-manage.c` uses command constants to drive state transitions; `ncsi-netlink.c` reads raw command headers from user-provided data.

## Risks

Wire layout drift is the main risk. Any padding, endian, or size change can corrupt packets or parse wrong fields. Flexible response structures such as `ncsi_rsp_gmcma_pkt` require length validation before iterating payload-provided counts. Command/response opcode constants must remain paired by the `+ 0x80` response convention. Checksum placement depends on payload alignment rules used by command and response code.

## Test and Build Signals

Build signals include no struct layout or flexible-array compiler errors and successful compilation of all NC-SI users. Runtime and packet tests should compare serialized command bytes and parsed response fields against NC-SI specification examples, including checksum offsets, padded payloads, statistics endian conversion, OEM payload offsets, and AEN payload lengths.
