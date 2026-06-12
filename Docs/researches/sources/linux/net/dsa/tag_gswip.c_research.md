# Research: sources/linux/net/dsa/tag_gswip.c

## Purpose
This file implements the Intel/Lantiq GSWIP PMAC special tag driver. It prepends a 4-byte TX PMAC header and decodes an 8-byte RX header to identify the ingress source port.

## Important APIs/Data Structures
- TX constants define source logical port, destination group, port-map enable/select, learning/class controls, and destination port map.
- RX constants define source physical port ID bits in byte 7.
- `gswip_netdev_ops` registers `DSA_TAG_PROTO_GSWIP` with 8 bytes of needed headroom.

## Control Flow
- TX pushes four bytes, marks the CPU/application source, selects ELAN destination group, enables port-map mode, and fills the destination port map from `dsa_xmit_port_mask()`.
- RX requires an 8-byte header, reads the source port from the header positioned before the Ethernet header, maps it to a user device, and pulls the RX header.

## Dependencies
- Uses Linux bitops/skbuff/Ethernet helpers and local `tag.h`.
- Depends on DSA source-port lookup through `dsa_conduit_find_user()`.

## Integration Points
- Registered as a DSA tag protocol for GSWIP-capable switch drivers.
- TX path relies on the DSA core providing enough skb headroom and invoking the tagger from `dsa_user_xmit()`.

## Risks
- RX accesses `skb->data - ETH_HLEN` after pull validation, relying on the conduit RX layout documented by the tagger.
- Needed headroom is set to the RX header length, larger than TX header length, to satisfy receive-side layout constraints.
- No offload forwarding mark is set, so bridge behavior depends on hardware/software expectations outside this file.

## Test/Build Signals
- Build coverage is the registered `DSA_TAG_PROTO_GSWIP` module alias.
- Packet tests should verify destination port-map encoding, source-port decode, and RX handling for all physical ports.
