# Research: sources/linux/net/dsa/tag_mtk.c

## Purpose
This file implements the MediaTek DSA special tag format. It inserts a 4-byte tag after the source MAC for untagged packets and combines tag metadata with existing 802.1Q or 802.1ad headers for tagged packets.

## Important APIs/Data Structures
- `MTK_HDR_LEN` is 4 bytes.
- TX fields encode tag type, destination port mask, and source-address learning disable.
- RX fields decode source port from `MTK_HDR_RECV_SOURCE_PORT_MASK`.
- `mtk_netdev_ops` registers `DSA_TAG_PROTO_MTK`.

## Control Flow
- TX sets skb queue mapping to the DSA user port index, chooses tag mode based on `skb->protocol`, allocates in-frame tag space only for untagged frames, and writes destination port map.
- RX validates pull length, reads the tag from the etype-header position, pulls and strips the tag, maps source port to user netdev, and marks the packet as hardware-forwarded.

## Dependencies
- Uses VLAN and Ethernet helpers, DSA header movement helpers, and local `tag.h`.
- Depends on `dsa_xmit_port_mask()` and `dsa_conduit_find_user()`.

## Integration Points
- Registered as a DSA tag protocol for MediaTek switch drivers.
- The queue mapping set on TX may be consumed by the conduit or switch-specific path.
- VLAN-tagged packet handling integrates with hardware that parses special and VLAN tags together.

## Risks
- Tagged and untagged TX paths differ in whether new headroom is allocated, so skb layout assumptions are important.
- RX always strips `MTK_HDR_LEN` from the etype-header position; malformed frames can be dropped only by length/user lookup checks.
- Source port mask is limited to three bits.

## Test/Build Signals
- Build signal is the `DSA_TAG_PROTO_MTK` alias and successful compilation with VLAN helpers.
- Packet tests should cover untagged, 802.1Q, 802.1ad, all port masks, and bridge forwarding offload marks.
