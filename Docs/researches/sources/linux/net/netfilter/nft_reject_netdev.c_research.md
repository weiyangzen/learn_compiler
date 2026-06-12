# Research: sources/linux/net/netfilter/nft_reject_netdev.c

## Purpose
`nft_reject_netdev.c` implements the nftables `reject` expression for netdev ingress. It creates and transmits Ethernet-framed IPv4/IPv6 ICMP unreachable or TCP reset packets when possible, otherwise drops.

## Important APIs/Data Structures
The expression private data is `struct nft_reject`. Helpers `nft_reject_netdev_send_v4_tcp_reset()`, `nft_reject_netdev_send_v4_unreach()`, `nft_reject_netdev_send_v6_tcp_reset()`, and `nft_reject_netdev_send_v6_unreach()` wrap `nf_reject_skb_*` constructors and send through `nft_reject_queue_xmit()`. Registered ops are held in `nft_reject_netdev_ops`.

## Control Flow
Evaluation first rejects broadcast and multicast Ethernet destinations by skipping response generation. It switches on `eth->h_proto` to distinguish IPv4 and IPv6, then switches on reject type. Raw ICMP unreachable uses the stored code, TCP reset calls the reset builder, and ICMPX uses shared IPv4/IPv6 mapping helpers. Unknown EtherTypes have no explicit reject protocol and are only dropped. All paths set `NF_DROP`.

## Dependencies
The file depends on Ethernet header helpers, netdev transmit functions, shared nft reject helpers, IPv4/IPv6 nf_reject skb constructors, and nf_tables netdev metadata.

## Integration Points
It registers the `reject` expression for `NFPROTO_NETDEV` and validates only `NF_NETDEV_INGRESS`. It is used by netdev-family nftables chains before packets enter higher-layer inet hooks.

## Risks
Because netdev ingress operates at L2, response packets must rebuild Ethernet headers correctly with source/destination swapped. Broadcast and multicast packets are intentionally not answered. Non-IP EtherTypes cannot receive a protocol-level reject. The helper relies on `nft_in(pkt)` as the egress device for the generated response.

## Test/Build Signals
Tests should cover IPv4/IPv6 ICMP unreachable, ICMPX, TCP reset, broadcast/multicast suppression, unsupported EtherTypes, ingress-only validation, and transmit path behavior on devices with standard Ethernet headers.
