# Research: sources/linux/net/dsa/tag_rtl8_4.c

## Purpose
This file implements Realtek 8-byte protocol 4 tags in both in-frame and tail-tag variants. It supports RTL8365MB-style tags with Realtek EtherType, protocol/reason fields, control flags, and TX/RX port masks.

## Important APIs/Data Structures
- `RTL8_4_TAG_LEN` is 8 bytes.
- `rtl8_4_write_tag()` builds the common tag body with EtherType, protocol, KEEP, learning-disable, and destination mask.
- `rtl8_4_read_tag()` validates EtherType/protocol, decodes reason and source port, sets skb destination, and marks non-trap traffic as hardware-forwarded.
- `rtl8_4_netdev_ops` registers the in-frame variant; `rtl8_4t_netdev_ops` registers the tail variant.

## Control Flow
- In-frame TX pushes 8 bytes and inserts the tag before EtherType.
- Tail TX computes pending checksums before appending 8 bytes at the tail.
- In-frame RX validates and reads the tag at etype-header position, pulls/strips it, and returns the packet.
- Tail RX linearizes the skb, reads the tag from the tail, trims it, and returns the packet.

## Dependencies
- Uses Linux bitfield/bits/Ethernet helpers and local `tag.h`.
- Depends on DSA source-port lookup, etype-header helpers, checksum helper, and skb trimming.

## Integration Points
- Registers two protocols via `module_dsa_tag_drivers()`: `rtl8_4` and `rtl8_4t`.
- Offload marks are based on the REASON field; trap reason avoids marking.

## Risks
- Tail tags can invalidate pending checksums; the tail TX path handles this with `skb_checksum_help()`.
- In-frame and tail variants share parser logic but different skb locations, so layout bugs affect only one path.
- Unsupported Realtek EtherType/protocol or unknown source port causes drops with ratelimited warnings.

## Test/Build Signals
- Build signal is both protocol aliases.
- Runtime tests should cover in-frame and tail variants, CHECKSUM_PARTIAL tail TX, trap versus forward reasons, protocol mismatch, and tag trimming.
