# Research: sources/linux/net/bridge/netfilter/nf_conntrack_bridge.c

## Purpose
This file implements native IPv4/IPv6 connection tracking for bridge packets. It defragments bridge traffic, invokes conntrack, confirms connections, and refragments packets before bridge egress when needed.

## Important APIs/data structures
Important hooks are `nf_ct_bridge_pre()`, `nf_ct_bridge_in()`, and `nf_ct_bridge_post()`, registered in `nf_ct_bridge_hook_ops`. Supporting helpers include `nf_ct_br_defrag4()`, `nf_ct_br_defrag6()`, `nf_ct_bridge_refrag()`, `nf_br_ip_fragment()`, and fragment metadata storage in `struct nf_bridge_frag_data`. The module registers `struct nf_ct_bridge_info bridge_info`.

## Control flow
Prerouting validates IPv4 or IPv6 headers, trims skb length to network length, defragments fragments using conntrack zones, and calls `nf_conntrack_in()`. Non-IP traffic is marked untracked. Local-in clears conntrack on promiscuous clones and avoids confirming shared multicast/broadcast clones too early. Postrouting confirms conntrack state and, when a saved maximum fragment size exists, saves Ethernet/VLAN metadata, fragments IPv4 or IPv6 packets, restores link-layer metadata on fragments, and queues them through bridge transmit.

## Dependencies
It depends on nf_conntrack core, IPv4 and IPv6 defragmentation helpers, bridge private transmit helpers, skb control block preservation, VLAN hwaccel helpers, and `nf_ct_bridge_register()`.

## Integration points
It is built by `CONFIG_NF_CONNTRACK_BRIDGE` and provides a native replacement for older bridge netfilter conntrack paths. It hooks into bridge prerouting, local-in confirmation, and postrouting confirmation priorities.

## Risks
Defragmentation temporarily repurposes `skb->cb`, so save/restore must preserve bridge metadata. Fragment geometry preservation is best-effort and falls back to slow fragmentation for cloned or linearized skbs. Promiscuous and multicast clones cannot be confirmed concurrently. Refragmentation must preserve VLAN tags and Ethernet headers.

## Test/build signals
Build with `CONFIG_NF_CONNTRACK_BRIDGE`, IPv4, and IPv6 defrag variants. Runtime checks should cover fragmented IPv4/IPv6 bridge traffic, conntrack zones, multicast/broadcast clones, promisc bridge delivery, postrouting refragmentation, VLAN-tagged fragments, and non-IP untracked traffic.
