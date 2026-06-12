# Research: sources/linux/net/bridge/br_netfilter_ipv6.c

## Purpose

`br_netfilter_ipv6.c` contains the IPv6-specific bridge netfilter pre-routing path. It validates IPv6 packets in the format expected by the IP stack, passes eligible bridged IPv6 packets into `NF_INET_PRE_ROUTING`, detects IPv6 DNAT, and then restores bridge context so normal bridge processing or routed delivery can continue.

The file is intentionally smaller than `br_netfilter_hooks.c`; it shares the common bridge netfilter metadata and continuation helpers from that file while specializing IPv6 header validation and route lookup.

## Important APIs/Data Structures

- `br_validate_ipv6`: validates packet length, IPv6 version, hop-by-hop header length, skb trimming, and clears `IP6CB`.
- `br_nf_pre_routing_ipv6`: entry point called by the common bridge pre-routing hook after encapsulation is pulled and IPv6 filtering is selected.
- `br_nf_pre_routing_finish_ipv6`: continuation after IPv6 netfilter pre-routing. It handles DNAT/routing decisions and returns the skb to bridge processing.
- `br_nf_ipv6_daddr_was_changed`: compares saved `nf_bridge->ipv6_daddr` with the current IPv6 destination.
- Shared structures include `struct sk_buff`, `struct nf_hook_state`, `struct nf_bridge_info`, `struct ipv6hdr`, `struct rtable`, and bridge devices recovered through `nf_bridge_get_physindev`.

## Control Flow

`br_nf_pre_routing_ipv6` first calls `br_validate_ipv6`. Invalid packets are dropped with an IP-header drop reason. Valid packets get bridge netfilter metadata through `nf_bridge_alloc`, then `setup_pre_routing` records the physical ingress device, switches `skb->dev` to the logical bridge or VLAN device, saves original protocol information, and orphans the skb.

The function saves the original IPv6 destination address in `nf_bridge->ipv6_daddr`, sets `skb->protocol` to IPv6, sets the transport header immediately after the IPv6 base header, and calls `NF_HOOK(NFPROTO_IPV6, NF_INET_PRE_ROUTING, ...)` with `br_nf_pre_routing_finish_ipv6` as the continuation.

`br_nf_pre_routing_finish_ipv6` restores packet type if it was temporarily changed from `PACKET_OTHERHOST`, clears `in_prerouting`, and saves IPv6 fragmentation maximum size from `IP6CB`. If the destination address changed, it drops the old dst, runs `ip6_route_input`, and either resumes bridge forwarding when the route output device is still the bridge logical device or rewrites the Ethernet destination to the bridge device address and marks the packet as host-routed. If the destination did not change, it installs the bridge parent rtable.

Both bridged and non-DNAT paths restore the original bridge protocol with `nf_bridge_update_protocol`, push bridge encapsulation back with `nf_bridge_push_encap_header`, reset `skb->dev` to the physical ingress bridge port, and call `br_nf_hook_thresh` to continue bridge pre-routing hooks before `br_handle_frame_finish`.

## Dependencies

This file depends on shared bridge netfilter helpers declared in `<net/netfilter/br_netfilter.h>` and implemented in `br_netfilter_hooks.c`, including `setup_pre_routing`, `nf_bridge_update_protocol`, `br_nf_hook_thresh`, and `br_nf_pre_routing_finish_bridge`.

It uses IPv6 core helpers such as `ipv6_payload_len`, `nf_ip6_check_hbh_len`, `ip6_route_input`, `IP6CB`, `__IP6_INC_STATS`, and IPv6 device/statistics structures. Bridge dependencies include `br_private.h`, `bridge_parent_rtable`, and `br_handle_frame_finish`.

## Integration Points

- `br_netfilter_hooks.c` calls `br_nf_pre_routing_ipv6` from the bridge pre-routing hook after checking bridge/sysctl options and pulling VLAN or PPPoE encapsulation.
- `br_nf_forward_ip` and `br_nf_dev_queue_xmit` in the common file call `br_validate_ipv6` for forward and post-routing fragmentation paths.
- IPv6 netfilter rules in `NF_INET_PRE_ROUTING` can modify the packet; this file interprets those modifications in bridge terms.
- The bridge pre-routing hook chain is resumed through `br_nf_hook_thresh`, so bridge hooks after `NF_BR_PRI_BRNF` still run.

## Risks

The transport header is set to `network_header + sizeof(struct ipv6hdr)`, while extension headers may exist. That matches the bridge netfilter pre-routing handoff design, but consumers must not assume this file fully parses all IPv6 extension headers beyond validating hop-by-hop length.

DNAT handling relies on comparing only destination address and then using IPv6 route lookup to distinguish bridged from routed outcomes. Incorrect route state or missing bridge parent rtable leads to skb drops.

Statistics require a valid `inet6_dev` from `skb->dev`; unusual device lifetime or namespace teardown paths could make error accounting sensitive.

Header restoration depends on shared encapsulation helpers from the common file. If `setup_pre_routing` or original protocol recording changes there, this file must stay in sync.

## Test/Build Signals

Build coverage should include IPv6 bridge netfilter enabled with VLAN and PPPoE filtering paths from the common file. Warnings around shared helper prototypes are important because this file is tightly coupled to `br_netfilter_hooks.c`.

Runtime tests should cover valid and malformed bridged IPv6 packets, hop-by-hop header validation, ip6tables pre-routing accept/drop/mangle, IPv6 DNAT that remains bridged, IPv6 DNAT that becomes routed, VLAN or PPPoE encapsulated IPv6 when enabled by sysctl, and bridge teardown while IPv6 netfilter paths are active.
