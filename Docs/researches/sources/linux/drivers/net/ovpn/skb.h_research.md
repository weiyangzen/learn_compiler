# Research: sources/linux/drivers/net/ovpn/skb.h

## Purpose
This header defines ovpn-specific skb control-block metadata and a helper to classify inner IP protocol versions safely.

## Important APIs/Data Structures
- `struct ovpn_cb` stores the associated peer, crypto key slot, temporary crypto memory, payload offset, and TCP `nosignal` flag.
- `ovpn_skb_cb()` casts `skb->cb` to `struct ovpn_cb` with a compile-time size check.
- `ovpn_ip_check_protocol()` verifies that the network header is accessible and returns `ETH_P_IP`, `ETH_P_IPV6`, or zero.

## Control Flow
`ovpn_ip_check_protocol()` first ensures an IPv4-sized header is linear/pullable, checks the IP version, then pulls an IPv6-sized header if needed. It returns zero on unsupported or unreadable data.

## Dependencies
It depends on Linux IPv4, IPv6, skb, socket, and type headers. The control block points to ovpn peer and crypto key-slot structures defined elsewhere.

## Integration Points
Crypto and transport paths use `ovpn_skb_cb()` to pass peer/key/temporary state through async or layered processing. Receive/transmit paths can use protocol classification before routing to peers or validating packets.

## Risks
The skb control block is shared storage; any lower layer that overwrites `skb->cb` can corrupt ovpn metadata. Protocol classification assumes `skb->network_header` is set appropriately before the helper is called.

## Test/Build Signals
Build-time `BUILD_BUG_ON()` catches control-block size growth. Runtime tests should cover linear and non-linear IPv4/IPv6 skbs, malformed short packets, and preservation of ovpn control-block fields through crypto and TCP/UDP send paths.
