# Research: sources/linux/net/dsa/tag_rzn1_a5psw.c

## Purpose
This file implements the Renesas RZ/N1 A5PSW DSA tag format. It inserts an 8-byte tag after source MAC with a custom marker, force-forward control, and port data fields.

## Important APIs/Data Structures
- `struct a5psw_tag` describes four 16-bit big-endian tag words and is size-checked against `A5PSW_TAG_LEN`.
- `ETH_P_DSA_A5PSW` is the tag marker.
- `A5PSW_CTRL_DATA_FORCE_FORWARD` and `A5PSW_CTRL_DATA_PORT` control forwarding and port decode.
- `a5psw_netdev_ops` registers `DSA_TAG_PROTO_RZN1_A5PSW`.

## Control Flow
- TX pads packets to minimum length, pushes 8 bytes, inserts the tag after source MAC, writes marker, force-forward bit, and destination port mask.
- RX validates length and marker, decodes source port from `ctrl_data`, maps to a user netdev, strips the tag, and marks hardware forwarding.

## Dependencies
- Uses bitfield, Ethernet, if_ether, DSA helpers, and local `tag.h`.
- Depends on `dsa_alloc_etype_header()` and `dsa_strip_etype_header()` for in-frame tag movement.

## Integration Points
- Registered under A5PSW protocol alias for Renesas switch drivers.
- Offload mark integration informs upper bridge layers that hardware has already forwarded eligible frames.

## Risks
- TX writes destination mask into `ctrl_data2_lo`, while RX decodes source port from `ctrl_data`; this follows hardware directionality and must not be unified accidentally.
- Invalid marker frames are dropped.
- Padding is required because the switch discards short ingress frames.

## Test/Build Signals
- Build signal is the A5PSW tag protocol alias.
- Runtime tests should cover short-frame padding, marker validation, source-port decode, and offload mark behavior.
