# Research: sources/linux/net/dsa/tag_lan9303.c

## Purpose
This file implements the SMSC/Microchip LAN9303 tagger, which uses a special VLAN tag to select TX behavior and report RX source port. The tag can request ALR lookup or direct port forwarding with STP override.

## Important APIs/Data Structures
- `LAN9303_TAG_LEN` is 4 bytes, matching an 802.1Q header.
- Tag bits include `LAN9303_TAG_TX_USE_ALR`, `LAN9303_TAG_TX_STP_OVERRIDE`, and RX trapped-to-CPU indicators for IGMP/STP.
- `lan9303_xmit_use_arl()` consults the switch private `struct lan9303` bridge state.
- `lan9303_netdev_ops` registers `DSA_TAG_PROTO_LAN9303`.

## Control Flow
- TX pushes a VLAN-sized tag after source MAC, chooses ALR lookup for bridged unicast traffic, otherwise encodes the destination port and STP override, then writes `ETH_P_8021Q`.
- RX obtains the tag from hwaccel VLAN metadata or from the packet, clears/pops it, decodes the low two source-port bits, maps to a user netdev, and marks hardware-forwarded packets except IGMP/STP traps.

## Dependencies
- Uses LAN9303 switch-private definitions from `linux/dsa/lan9303.h`, VLAN helpers, Ethernet helpers, and local `tag.h`.
- Depends on DSA conduit source-port lookup and offload mark helper.

## Integration Points
- Registered as `DSA_TAG_PROTO_LAN9303` for LAN9303-family switch drivers.
- Integrates with bridge behavior by switching between ALR lookup and direct port tagging based on `chip->is_bridged` and destination multicast status.

## Risks
- TX behavior depends on switch private bridge state; stale `is_bridged` can affect learning and direct forwarding.
- RX accepts both hwaccel and in-frame VLAN layouts, so changes to conduit VLAN handling can affect decoding.
- Only two source-port bits are used.

## Test/Build Signals
- Build signal is successful registration of the LAN9303 tag driver.
- Runtime tests should cover bridged unicast ALR, multicast/direct TX, hwaccel VLAN RX, in-frame VLAN RX, and trapped IGMP/STP frames.
