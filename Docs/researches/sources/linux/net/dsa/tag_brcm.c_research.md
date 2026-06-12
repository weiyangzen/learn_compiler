# Research: sources/linux/net/dsa/tag_brcm.c

## Purpose
This file implements multiple Broadcom DSA tag formats: modern 4-byte in-frame tags, legacy 6-byte tags, legacy tags with original FCS preservation, and prepended 4-byte tags. It normalizes the variants into registered `dsa_device_ops` instances selected by Kconfig.

## Important APIs/Data Structures
- Modern constants describe ingress opcode, traffic class, tag enforcement, destination map, egress reason code, and source port fields.
- Legacy constants describe the `0x8874` marker, length encoding, egress type, and 4-bit port ID.
- `brcm_tag_xmit_ll()` and `brcm_tag_rcv_ll()` are shared helpers for modern in-frame and prepended formats.
- Registered ops include `brcm_netdev_ops`, `brcm_legacy_netdev_ops`, `brcm_legacy_fcs_netdev_ops`, and `brcm_prepend_netdev_ops`, guarded by config symbols.

## Control Flow
- Modern TX pads short frames, pushes a 4-byte tag, optionally creates space after source MAC, writes ingress opcode/traffic class and destination port map, and encodes the desired conduit queue with `BRCM_TAG_SET_PORT_QUEUE()`.
- Modern RX validates opcode and reason-code reserved bits, decodes source port, pulls the tag, strips etype header when appropriate, and marks non-link-local frames as already forwarded.
- Legacy RX decodes source port from byte 5, optionally strips an internal VID-0 VLAN header, removes tag bytes, and marks non-link-local traffic as offloaded.
- Legacy FCS TX computes the original Ethernet FCS, encodes original length, and appends the FCS after inserting the legacy tag.

## Dependencies
- Uses `linux/dsa/brcm.h` for Broadcom queue encoding, Linux VLAN/Ethernet helpers, CRC32 for legacy-FCS mode, and local `tag.h`.
- Depends on DSA skb header helpers such as `dsa_alloc_etype_header()`, `dsa_etype_header_pos_tx()`, and `dsa_strip_etype_header()`.

## Integration Points
- Exposes up to four tag protocols to the DSA tag driver registry through `module_dsa_tag_drivers()`.
- Interacts with conduit queue selection by rewriting skb queue mapping for Broadcom-specific CPU port queue routing.
- RX maps source ports through `dsa_conduit_find_user()` and uses DSA offload forwarding marks for bridge integration.

## Risks
- Several variants are compile-time conditional; build coverage can miss inactive formats.
- Modern RX drops reserved reason codes and nonzero egress opcodes, which is safe but can hide unsupported hardware behavior.
- Legacy FCS manipulation is sensitive to skb padding and length accounting.
- Tag placement differs between in-frame and prepended modes, so offset errors can corrupt Ethernet headers.

## Test/Build Signals
- Build coverage should enable each Broadcom tag Kconfig option at least once.
- Runtime tests should cover modern in-frame, prepended, legacy, and legacy-FCS TX/RX with short packets, link-local traffic, and VLAN VID-0 stripping.
- Packet capture should show correct tag position and correct source-port demultiplexing.
