# Research: sources/linux/net/dsa/tag_rtl4_a.c

## Purpose
This file implements the Realtek 4-byte protocol A tagger, currently for RTL8366RB-style tags. It inserts a Realtek EtherType and 16-bit protocol/port word between source MAC and EtherType.

## Important APIs/Data Structures
- `RTL4_A_HDR_LEN` is 4 bytes.
- `RTL4_A_PROTOCOL_RTL8366RB` identifies the supported protocol in the upper four bits.
- `rtl4a_netdev_ops` registers `DSA_TAG_PROTO_RTL4_A`.

## Control Flow
- TX pads frames to Ethernet minimum, pushes 4 bytes, inserts `ETH_P_REALTEK`, writes the protocol value and destination port mask.
- RX validates pull length, checks Realtek EtherType, passes through non-Realtek frames unchanged, validates protocol, decodes source port, strips the tag, and marks forwarding offload.

## Dependencies
- Uses Linux Ethernet/bits helpers and local `tag.h`.
- Depends on DSA etype-header helpers and conduit source-port lookup.

## Integration Points
- Registered as the `rtl4a` DSA tag protocol.
- RX integrates with bridge offload via `dsa_default_offload_fwd_mark()`.

## Risks
- Non-Realtek EtherType packets are passed through despite the tagger being selected; this is intentional but can mask unexpected conduit traffic.
- Unsupported Realtek protocol values are dropped.
- Port is taken from the low byte even though destination masks may have wider semantics.

## Test/Build Signals
- Build signal is the `DSA_TAG_PROTO_RTL4_A` alias.
- Runtime tests should include minimum-size frames, non-Realtek pass-through, wrong protocol drops, and all expected source ports.
