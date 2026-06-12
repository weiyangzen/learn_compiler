# Research: sources/linux/net/dsa/tag_hellcreek.c

## Purpose
This file implements the Hirschmann Hellcreek TSN switch trailer tag format. It appends a one-byte destination port mask on TX and consumes a one-byte source-port trailer on RX.

## Important APIs/Data Structures
- `HELLCREEK_TAG_LEN` is 1 byte.
- `hellcreek_netdev_ops` registers `.needed_tailroom`, `.xmit`, `.rcv`, and protocol `DSA_TAG_PROTO_HELLCREEK`.

## Control Flow
- TX computes software checksums if needed before appending the trailer, then writes `dsa_xmit_port_mask()`.
- RX reads the last byte, uses the low two bits as source port, maps the packet to a user netdev, trims the trailer, and marks the frame as hardware-forwarded.

## Dependencies
- Uses skb helpers, DSA core helpers, and local `tag.h`.
- Depends on `dsa_conduit_find_user()` for source-port demultiplexing.

## Integration Points
- Registered through `module_dsa_tag_driver()` for Hellcreek switch drivers.
- Offload mark integration avoids duplicate software bridge forwarding for frames already handled by hardware.

## Risks
- Trailer tags require checksum completion before appending; missing this would include tag bytes in transport checksums.
- RX assumes the skb contains at least the trailer byte; there is no explicit length check before tail access.
- Only two source-port bits are decoded.

## Test/Build Signals
- Build signal is successful alias generation for `DSA_TAG_PROTO_HELLCREEK`.
- Runtime tests should include checksum-partial TX, each source port, invalid or too-short RX buffers, and bridge forwarding behavior.
