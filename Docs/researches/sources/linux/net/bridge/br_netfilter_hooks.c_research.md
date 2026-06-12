# Research: sources/linux/net/bridge/br_netfilter_hooks.c

## Purpose

`br_netfilter_hooks.c` connects Linux bridge forwarding to IPv4, IPv6, and ARP netfilter hooks. It lets bridged packets traverse iptables/ip6tables/arptables-style hooks while preserving bridge-specific metadata such as physical ingress and egress devices, original encapsulation, bridge-local routing decisions, DNAT handling, and fragmentation constraints.

The file registers bridge netfilter hooks lazily when a bridge device appears in a network namespace, provides per-netns sysctls for bridge netfilter behavior, and exports callback glue used by the bridge device transmit path for bridged DNAT packets.

## Important APIs/Data Structures

- `struct brnf_net`: per-network-namespace state. It tracks whether hooks are registered and stores sysctl-controlled flags: `call_iptables`, `call_ip6tables`, `call_arptables`, `filter_vlan_tagged`, `filter_pppoe_tagged`, and `pass_vlan_indev`.
- `struct nf_bridge_info`: skb extension allocated with `nf_bridge_alloc`/`skb_ext_add`. This file records original protocol, physical devices, pre-routing state, DNAT state, original IPv4 destination, fragmentation size, packet type adjustments, and neighbour header restore data.
- `struct brnf_frag_data`: per-CPU temporary storage used while refragmenting bridged packets after netfilter processing.
- Protocol classifiers include `IS_IP`, `IS_IPV6`, `IS_ARP`, `is_vlan_ip`, `is_vlan_ipv6`, `is_vlan_arp`, `is_pppoe_ip`, and `is_pppoe_ipv6`.
- Encapsulation helpers include `nf_bridge_encap_header_len`, `nf_bridge_pull_encap_header`, `nf_bridge_pull_encap_header_rcsum`, `nf_bridge_update_protocol`, and `nf_bridge_push_encap_header` from bridge netfilter headers.
- Main hooks are `br_nf_pre_routing`, `br_nf_forward`, `br_nf_post_routing`, optional `br_nf_local_in`, and `ip_sabotage_in`.
- Continuation helpers include `br_nf_pre_routing_finish`, `br_nf_pre_routing_finish_bridge`, `br_nf_forward_finish`, `br_nf_dev_queue_xmit`, `br_nf_hook_thresh`, and `br_nf_dev_xmit`.

## Control Flow

At module initialization, `br_netfilter_init` registers per-netns operations and a netdevice notifier, then installs `nf_br_ops`. When a bridge master is registered, `brnf_device_event` registers `br_nf_ops` for that namespace. Namespace exit unregisters hooks and sysctls.

Bridge pre-routing enters `br_nf_pre_routing`. The hook verifies encapsulation header availability, finds the bridge port and bridge, checks namespace and bridge options, and decides whether IPv4, IPv6, ARP, VLAN-encapsulated, or PPPoE-encapsulated traffic should be passed to higher-layer netfilter. IPv4 packets are validated locally, get `nf_bridge_info`, have original destination saved, and are submitted to `NF_INET_PRE_ROUTING`. IPv6 packets are delegated to `br_nf_pre_routing_ipv6` in the companion file.

After IPv4 pre-routing, `br_nf_pre_routing_finish` decides how to resume bridge processing. If DNAT changed the IPv4 destination, it runs route lookup. If the route still points to the bridge device, it resumes bridge pre-routing threshold processing and eventually `br_nf_pre_routing_finish_bridge`; otherwise it rewrites the destination MAC to the bridge device and lets the packet be routed. If the destination did not change, it installs the bridge parent rtable and resumes bridge processing.

Forwarding enters `br_nf_forward`. IPv4 and IPv6 traffic go through `br_nf_forward_ip`, which unshares bridge metadata for cloned skb paths, pulls encapsulation, validates the IP header, records physical egress, and calls `NF_INET_FORWARD` with logical bridge devices while physdev metadata carries real ports. ARP traffic goes through `br_nf_forward_arp` and `NF_ARP_FORWARD` when enabled.

Post-routing enters `br_nf_post_routing`. It only handles packets that have bridge netfilter metadata and a physical output device. It selects IPv4 or IPv6, pulls encapsulation, calls `NF_INET_POST_ROUTING`, and then `br_nf_dev_queue_xmit` restores encapsulation and either transmits directly or refragments before transmit.

`br_nf_dev_queue_xmit` enforces MTU and fragmentation behavior after netfilter mangling. It restores original bridge protocol/encapsulation, checks GSO and MTU, and for oversized IPv4/IPv6 packets uses per-CPU `brnf_frag_data` plus `ip_do_fragment` or `ip6_fragment` to push bridge headers back for each fragment.

`ip_sabotage_in` prevents locally destined bridge packets from traversing IP pre-routing twice. The optional conntrack `br_nf_local_in` confirms unconfirmed conntrack entries for non-host multicast/broadcast bridge clones before upper layers can clone them further.

## Dependencies

This file depends on bridge internals from `br_private.h`, bridge netfilter definitions from `<net/netfilter/br_netfilter.h>`, generic netfilter hook infrastructure, IPv4/IPv6 routing and validation helpers, ARP netfilter, VLAN and PPPoE header definitions, per-netns generic storage, sysctl support when enabled, and conntrack hooks when `CONFIG_NF_CONNTRACK` is enabled.

It calls functions implemented elsewhere in the bridge stack such as `br_handle_frame_finish`, `br_forward_finish`, `br_dev_queue_push_xmit`, `bridge_parent_rtable`, `br_port_get_rcu`, and `br_opt_get`. It also calls IPv6-specific helpers implemented in `br_netfilter_ipv6.c`.

## Integration Points

- Bridge hook registration uses `NFPROTO_BRIDGE` hooks at pre-routing, local-in, forward, and post-routing priorities, plus IPv4/IPv6 sabotage hooks at `NF_INET_PRE_ROUTING`.
- Bridge sysctls under `net/bridge` control whether bridged packets call iptables, ip6tables, arptables, and whether VLAN/PPPoE tagged traffic is filtered.
- `nf_br_ops.br_dev_xmit_hook` lets bridge device transmit detect `bridged_dnat` and finish bridge forwarding after neighbour output rewrote headers.
- The physdev netfilter match relies on `nf_bridge_info` physical ingress/egress metadata populated here.
- IPv6 validation and pre-routing finish are split into `br_netfilter_ipv6.c`; IPv4 validation and most shared machinery live here.

## Risks

Header ownership and skb offsets are delicate. The file repeatedly pulls and pushes VLAN/PPPoE/L2 encapsulation while switching between bridge and IP netfilter views; a missed restore can corrupt packet headers or confuse later hooks.

DNAT routing decisions are subtle. Packets may remain bridged, become routed, or use neighbour output to continue bridge forwarding. The code must preserve the original source MAC while allowing neighbour code to rewrite destination headers.

Fragmentation is a known weak point. The file comments that preserving original fragment boundaries would be better than refragmenting. MTU reduction for PPPoE and `frag_max_size` propagation are important to avoid oversized frames.

Cloned multicast/broadcast skbs with conntrack metadata can race confirmation paths. The local-in conntrack workaround assumes specific reference-count and sharing conditions.

Namespace hook registration is lazy and bridge-device-triggered. Any mismatch between notifier state, per-netns cleanup, and sysctl lifetime could leak hooks or leave bridge netfilter disabled unexpectedly.

## Test/Build Signals

Builds should cover sysctl enabled/disabled, conntrack enabled/disabled, IPv6 enabled/disabled, IPv4/IPv6 defragmentation enabled/disabled, VLAN, and PPPoE configurations. Useful compile signals include hook prototype mismatches, missing bridge netfilter symbols, and conditional references to IPv6 or conntrack APIs.

Runtime tests should exercise bridged IPv4/IPv6 pre-routing, forwarding, and post-routing netfilter rules; ARP filtering; VLAN-tagged and PPPoE-tagged filtering sysctls; DNAT that remains on the same bridge; DNAT that routes out elsewhere; multicast/broadcast conntrack confirmation; MTU-triggered fragmentation; and module/netns teardown after bridge device registration.
