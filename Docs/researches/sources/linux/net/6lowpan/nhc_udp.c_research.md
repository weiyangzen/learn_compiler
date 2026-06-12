# Research: sources/linux/net/6lowpan/nhc_udp.c

## Purpose
This file implements RFC6282 UDP next-header compression and uncompression for 6LoWPAN. It is the substantive NHC codec in this group, translating between wire-compressed UDP port encodings and a normal Linux `struct udphdr`.

## Important APIs/data structures
- `udp_compress()` emits RFC6282 UDP NHC bytes and compressed port fields.
- `udp_uncompress()` reconstructs a `struct udphdr` from compressed bytes and pushes it back onto the skb.
- Port compression constants distinguish all-inline, destination 8-bit, source 8-bit, and both-ports 4-bit modes.
- `LOWPAN_NHC(nhc_udp, ...)` registers the handler for `NEXTHDR_UDP` with `sizeof(struct udphdr)` as the original header length.

## Control flow
Compression reads the current `udp_hdr(skb)`. If both ports are in the `0xF0B0` 4-bit-compressible range, one byte carries both low nibbles. If only one port is in the `0xF000` 8-bit-compressible range, the other port stays inline. Otherwise both ports are emitted inline. The checksum is always emitted inline. Uncompression consumes the NHC control byte, reconstructs ports according to the low mode bits, rejects checksum elision, infers UDP length from IEEE 802.15.4 datagram size when present or from remaining skb length otherwise, ensures writable headroom with `skb_cow()`, pushes a full UDP header, and copies it to linear skb data.

## Dependencies
The file uses `nhc.h`, UDP/IP header definitions, skb mutation helpers, `lowpan_fetch_skb()`, `lowpan_push_hc_data()`, lowpan device type accessors, and the IEEE 802.15.4 skb control block when available.

## Integration points
`nhc.c` calls the callbacks during IPHC packet compression and uncompression. The result is consumed by the normal IPv6/UDP stack after `hdr->nexthdr` is restored to `NEXTHDR_UDP` and the transport header is reset.

## Risks
Checksum elision is explicitly unsupported on receive, so compressed packets with the checksum-elided bit are rejected. UDP length inference depends on lower-layer metadata; incorrect `d_size` or skb length can produce malformed restored headers. Compression assumes `udp_hdr(skb)` is valid and that `nhc.c` has set transport header state for raw sockets. Port range arithmetic must stay consistent with RFC6282 reserved ranges.

## Test/build signals
Build requires UDP header definitions and 6LoWPAN helpers. Runtime tests should cover all four port compression modes, checksum inline handling, malformed short packets, IEEE 802.15.4 datagram-size based length inference, and round-trip delivery into UDP sockets.
