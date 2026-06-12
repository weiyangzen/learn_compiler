# Research: sources/linux/drivers/net/usb/lg-vl600.c

## Purpose
This file implements the usbnet glue for the Ethernet data interface of the LG VL600 LTE modem. The device presents a CDC Ethernet-like interface but requires proprietary per-frame and per-packet encapsulation, so this driver wraps outgoing Ethernet frames and reconstructs incoming Ethernet frames from modem-specific headers.

## Important APIs/Data Structures
`struct vl600_frame_hdr` describes the outer proprietary frame header with length, serial, packet count, flags, and magic. `struct vl600_pkt_hdr` replaces the Ethernet header inside each packet while preserving the protocol field position. `struct vl600_state` stores an in-progress RX fragment in `current_rx_buf`.

Key usbnet callbacks are `vl600_bind`, `vl600_unbind`, `vl600_rx_fixup`, and `vl600_tx_fixup`, collected in `vl600_info`. The USB ID table binds vendor/product `0x1004:0x61aa` when the interface reports CDC Ethernet class/subclass/protocol.

## Control Flow
Bind allocates `vl600_state`, delegates descriptor setup to `usbnet_cdc_bind`, stores driver-private state, disables ARP with `IFF_NOARP`, and enables multicast for IPv6 NDP. Unbind frees any partially assembled RX skb and delegates to `usbnet_cdc_unbind`.

RX fixup validates frame magic, supports a batch split across multiple USB frames by accumulating data in `current_rx_buf`, then walks `pkt_cnt` packet records. For each packet it reconstructs an Ethernet header, copies ARP addresses from the payload when needed, otherwise uses a zero source and the netdev address as destination, and rewrites inbound IPv6 packets that arrive with IPv4 ethertype. Multiple packets in a batch are cloned and returned with `usbnet_skb_return`; the last packet is returned to usbnet or consumed if it came from the assembly buffer.

TX fixup rejects non-Ethernet-sized packets, ensures headroom/tailroom, overwrites the Ethernet header-shaped area with a VL600 packet header, forces the protocol field to IPv4 as expected by the modem, pushes the outer frame header, increments a static serial, and pads to a 4-byte boundary.

## Dependencies
The driver depends on usbnet CDC helpers, skb headroom/tailroom manipulation, Ethernet helpers, endian helpers, netdevice flags, and USB module registration. It relies on usbnet's `FLAG_RX_ASSEMBLE` behavior for fragmented proprietary frames.

## Integration Points
`vl600_info` integrates with usbnet through CDC bind/status handling and RX/TX fixups. The resulting netdev is a WWAN-like Ethernet interface with no meaningful ARP layer, while upper IP layers see reconstructed Ethernet frames.

## Risks
RX assembly depends on trusting the outer frame length after magic validation; bad lengths can hold memory until a later error path frees the fragment. The code does not allow a new batch to start in the same frame where another ends, matching the device behavior but making malformed aggregation a drop case. TX uses a static serial shared across devices. IPv6 ethertype rewriting is heuristic based on the L3 version nibble because the modem reports IPv6 as IPv4.

## Test/Build Signals
Build requires usbnet and CDC Ethernet support. Runtime tests should cover probe of `0x1004:0x61aa`, DHCP or static IPv4, IPv6 NDP/multicast, split RX frame reassembly, multi-packet RX batches, malformed magic/length drops, TX encapsulation padding, and suspend/resume through usbnet callbacks.
