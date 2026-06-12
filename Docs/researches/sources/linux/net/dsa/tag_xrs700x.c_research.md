# Research: sources/linux/net/dsa/tag_xrs700x.c

## Purpose
This file implements the XRS700x one-byte trailer tag format. It appends a destination port mask on TX and decodes the first set bit from the RX trailer as the source port.

## Important APIs/Data Structures
- The tag length is one byte and is represented through `.needed_tailroom = 1`.
- `xrs700x_netdev_ops` registers `DSA_TAG_PROTO_XRS700X`.

## Control Flow
- TX appends one byte containing `dsa_xmit_port_mask()`.
- RX reads the final byte, converts the first set bit to a zero-based source port with `ffs() - 1`, maps to a user netdev, trims the trailer, and marks the packet as hardware-forwarded.

## Dependencies
- Uses Linux bitops and local `tag.h`.
- Depends on DSA port-mask and source-port lookup helpers.

## Integration Points
- Registered as the XRS700x DSA tag protocol.
- Offload marks integrate RX traffic with bridge forwarding avoidance.

## Risks
- RX does not check skb length before reading the final byte.
- `ffs()` chooses the first set bit; multi-bit trailers are not treated as errors.
- Tail tags may interact with checksum offload, but TX does not explicitly resolve partial checksums.

## Test/Build Signals
- Build signal is the XRS700x protocol alias.
- Runtime tests should cover zero trailer byte, multi-bit trailer byte, all valid source ports, and bridge offload behavior.
