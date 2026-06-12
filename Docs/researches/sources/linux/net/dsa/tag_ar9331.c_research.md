# Research: sources/linux/net/dsa/tag_ar9331.c

## Purpose
This file implements the DSA tag driver for the Atheros AR9331 built-in switch. It adds and removes a 2-byte little-endian header that carries version, direction, reserved bits, priority/type fields, and source/destination port.

## Important APIs/Data Structures
- `AR9331_HDR_LEN` is 2 bytes and `AR9331_HDR_VERSION` is expected on RX.
- Bit masks use `FIELD_PREP()` and `FIELD_GET()` for version, priority, type, broadcast/from-CPU, reserved, and port number fields.
- `ar9331_netdev_ops` registers `.xmit`, `.rcv`, `.needed_headroom`, and protocol `DSA_TAG_PROTO_AR9331`.

## Control Flow
- TX pushes two bytes at the skb head, writes version, from-CPU marker, reserved bits, and the target DSA user port index.
- RX validates that enough bytes are present, checks the version, rejects frames marked from CPU, pulls the tag, decodes source port, and maps it to a user netdev with `dsa_conduit_find_user()`.
- Registration is via `module_dsa_tag_driver(ar9331_netdev_ops)`.

## Dependencies
- Uses Linux bitfield and Ethernet helpers plus local `tag.h`.
- Depends on DSA user-port lookup and the DSA core transmit path invoking the tagger callbacks.

## Integration Points
- Integrated as a `dsa_device_ops` provider selected by `DSA_TAG_PROTO_AR9331`.
- The RX path feeds decoded frames into the DSA user interface chosen from switch ID 0 and the decoded port.

## Risks
- RX only accepts a single version and drops from-CPU-marked packets; mismatched hardware encoding causes silent packet loss after one warning.
- The implementation assumes switch ID 0.
- Reserved bits are set for AR9331 compatibility, with comments noting AR8216 differs.

## Test/Build Signals
- Build signal is successful compilation and module alias generation for `DSA_TAG_PROTO_AR9331`.
- Runtime tests should inject valid and invalid version headers, from-CPU headers, and all user port IDs to confirm forwarding and drops.
