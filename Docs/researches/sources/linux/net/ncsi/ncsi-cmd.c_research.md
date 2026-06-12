# Research: sources/linux/net/ncsi/ncsi-cmd.c

## Purpose

This file serializes NC-SI command requests into Ethernet skbs, allocates request tracking entries, starts response timers, and transmits packets through the netdevice transmit path.

## Important APIs and Data Structures

The externally visible APIs are `ncsi_calculate_checksum()` and `ncsi_xmit_cmd()`. Local command handlers build packet variants for default commands, Select Package, Disable Channel, Reset Channel, AEN Enable, Set Link, Set VLAN Filter, Enable VLAN, Set MAC Address, broadcast/multicast filters, flow control, and OEM payloads.

The dispatch table `ncsi_cmd_handlers[]` maps NC-SI command type to payload length and builder function. `struct ncsi_cmd_arg` supplies device, package/channel, request flags, payload data, and generic netlink metadata. `struct ncsi_request` records the allocated skb, packet ID, timeout, and optional netlink response routing.

## Control Flow

`ncsi_xmit_cmd()` selects a handler. Netlink-driven raw commands intentionally use the OEM generic handler for serialization, while ordinary state-machine commands use their requested type. The selected handler determines payload length unless the table uses `-1`, then `ncsi_alloc_command()` obtains a request entry and allocates an skb sized for link-layer headroom, tailroom, NC-SI header, payload padding, checksum, and minimum Ethernet frame padding.

The builder populates payload fields, then `ncsi_cmd_build_header()` fills common header fields and computes the checksum over header plus payload. `ncsi_xmit_cmd()` then prepends an Ethernet header, starts a one-second request timer, takes an skb reference, and calls `dev_queue_xmit()`.

## Dependencies

The file depends on private NC-SI state, packet layouts in `ncsi-pkt.h`, netdevice/skbuff APIs, Ethernet helpers, generic netlink metadata for netlink-driven requests, and request allocation/free helpers from `ncsi-manage.c`.

## Integration Points

All NC-SI state-machine transitions in `ncsi-manage.c`, raw netlink command sends in `ncsi-netlink.c`, and event-driven monitor requests use `ncsi_xmit_cmd()`. Responses are matched back to the allocated request by packet ID in `ncsi-rsp.c`, and timeouts are handled by request timers initialized in management.

## Risks

Payload length, alignment, and checksum placement are critical. OEM commands use caller-supplied payload length and data, so bad netlink or vendor command data can create malformed commands if not validated before this layer. Request flags are compared exactly for netlink-driven behavior; adding bit combinations could bypass netlink tracking. The command skb is retained by the request while a transmit reference is queued, so error paths must free the request exactly once.

## Test and Build Signals

Build signals are successful compilation with all packet structs available. Runtime signals include correct command bytes on the wire for each table entry, response matching by request ID, one-second timeout handling for dropped responses, and netlink raw command replies. Packet-level tests should verify checksum calculation, 32-bit payload padding, minimum Ethernet frame padding, and source MAC selection after get-MAC-address state sets `gma_flag`.
