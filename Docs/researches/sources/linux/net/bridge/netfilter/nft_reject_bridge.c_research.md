# Research: sources/linux/net/bridge/netfilter/nft_reject_bridge.c

## Purpose
This file implements nftables bridge-family `reject` expressions. It emits IPv4/IPv6 TCP resets or ICMP/ICMPv6 unreachable packets for eligible unicast bridge frames, then drops the original packet.

## Important APIs/data structures
The module registers `struct nft_expr_type nft_reject_bridge_type` with `struct nft_reject` private data. Helpers include `nft_reject_br_push_etherhdr()`, IPv4 and IPv6 TCP reset/unreach send helpers, and `nft_reject_bridge_eval()`.

## Control flow
Evaluation ignores broadcast and multicast destinations for reply generation, switches on the Ethernet protocol, builds an IPv4 or IPv6 reject skb using nf_reject helpers, pushes a reversed Ethernet header and preserved VLAN tag, forwards the generated packet through the ingress bridge port, and sets the original verdict to `NF_DROP`. Validation restricts use to bridge prerouting and local-in hooks.

## Dependencies
It depends on nftables reject core, IPv4 and IPv6 nf_reject helpers, bridge forwarding helpers, Ethernet/VLAN header handling, and bridge netfilter hook constants.

## Integration points
It is built by `CONFIG_NFT_BRIDGE_REJECT`, which depends on nft reject and IPv4/IPv6 reject helpers. It provides the bridge-family implementation behind nftables reject rules.

## Risks
Reject replies need a valid ingress bridge port because the old skb device can be either bridge device or bridge port depending on hook. Broadcast and multicast frames are deliberately not answered. VLAN tag preservation must mirror the original frame. Unsupported EtherTypes are silently dropped without explicit reject packets.

## Test/build signals
Build with `CONFIG_NFT_BRIDGE_REJECT`, `NF_REJECT_IPV4`, and `NF_REJECT_IPV6`. Runtime checks should reject IPv4 TCP, IPv4 ICMP unreachable, IPv6 TCP, IPv6 unreachable, ICMPX mappings, VLAN-tagged packets, broadcast/multicast suppression, and invalid hook placement.
