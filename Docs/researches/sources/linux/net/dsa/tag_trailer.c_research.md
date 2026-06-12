# Research: sources/linux/net/dsa/tag_trailer.c

## Purpose
This file implements a generic 4-byte trailer tag protocol used by some switches. The tag is appended after payload on TX and stripped from the tail on RX.

## Important APIs/Data Structures
- The fixed trailer bytes are `[0x80, port mask, 0x10, 0x00]` on TX.
- RX validates trailer marker and reserved bits before accepting a frame.
- `trailer_netdev_ops` registers `DSA_TAG_PROTO_TRAILER` with 4 bytes of needed tailroom.

## Control Flow
- TX appends four trailer bytes and stores the DSA destination mask in byte 1.
- RX linearizes the skb, validates the last four bytes, extracts source port from the low three bits of byte 1, maps to a user netdev, and trims the trailer.

## Dependencies
- Uses Ethernet/list/slab includes and local `tag.h`.
- Depends on DSA port-mask and conduit source-port lookup helpers.

## Integration Points
- Registered as the `trailer` DSA tag protocol.
- Provides a simple tail-tag implementation for switch drivers whose hardware expects this trailer layout.

## Risks
- Tail tags can affect checksums, but this file does not explicitly compute pending checksums before TX.
- RX requires linearization and assumes the final four bytes belong to the tag.
- No offload forwarding mark is set in RX, unlike many other taggers in this group.

## Test/Build Signals
- Build signal is the trailer protocol alias.
- Runtime tests should cover valid trailers, invalid marker bits, source port decode, skb linearization failure, and bridge forwarding behavior.
