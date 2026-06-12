# Research: sources/linux/net/netfilter/ipvs/ip_vs_xmit.c

## Purpose
`ip_vs_xmit.c` implements the packet transmit side of IP Virtual Server. It selects and prepares output routes, rewrites or encapsulates packets for the supported forwarding methods, and hands packets back to netfilter or the IP output path. The transmitters cover null/local continuation, bypass forwarding, NAT/masquerade forwarding, IP tunneling with IPIP/GUE/GRE, direct routing, and ICMP/ICMPv6 handling for virtual-service connections.

## Important APIs/Data Structures
Key exported transmitters are `ip_vs_null_xmit()`, `ip_vs_bypass_xmit()`, `ip_vs_nat_xmit()`, `ip_vs_tunnel_xmit()`, `ip_vs_dr_xmit()`, and `ip_vs_icmp_xmit()`, with IPv6 variants under `CONFIG_IP_VS_IPV6`. They operate on `struct sk_buff`, `struct ip_vs_conn`, `struct ip_vs_protocol`, and parsed `struct ip_vs_iphdr`.

The route cache is held as `struct ip_vs_dest_dst` behind `struct ip_vs_dest::dest_dst`, protected by RCU and `dest->dst_lock`. The `IP_VS_RT_MODE_*` flags describe whether a route may be local, non-local, redirected, connected to a chosen source address, known next-hop, or tunnel-specific. Tunnel processing uses destination fields such as `dest->tun_type`, `dest->tun_flags`, and `dest->tun_port`.

## Control Flow
Route setup flows through `__ip_vs_get_out_rt()` for IPv4 and `__ip_vs_get_out_rt_v6()` for IPv6. These functions reuse or refresh cached destination routes, reject invalid local/non-local transitions through `crosses_local_route_boundary()`, decrement TTL or hop limit, account for tunnel header overhead in MTU checks, send ICMP too-big errors when needed, and install the chosen `dst` on the skb.

NAT transmitters fill missing client ports for no-client-port connections, route to the real server, reject unsafe DNAT to loopback or duplicate synced local tuples, make the skb writable, call the protocol DNAT handler, rewrite the destination address, and finish with `ip_vs_nat_send_or_cont()`. Tunnel transmitters route to the tunnel endpoint, reserve headroom, prepare the inner packet, set GSO/offload metadata, optionally add GUE or GRE headers, push the outer IPv4 or IPv6 header, confirm or reset conntrack state through `ip_vs_tunnel_xmit_prepare()`, and send via `ip_local_out()` or `ip6_local_out()`. Direct-routing and bypass paths mostly route, update checksums where needed, set `ignore_df`, and continue with `ip_vs_send_or_cont()`.

## Dependencies
This file depends heavily on core IP routing (`ip_route_output_key`, `ip6_route_output`, `xfrm_lookup`), destination cache APIs, skb mutation helpers, IPv4/IPv6 checksum and MTU helpers, GUE/GRE tunnel helpers, netfilter hook reinjection through `NF_HOOK`, IPVS connection/protocol helpers from `<net/ip_vs.h>`, and optional conntrack integration.

## Integration Points
The transmitters are invoked from IPVS packet handling in LOCAL_IN, LOCAL_OUT, and for ICMP in some FORWARD cases. They integrate with IPVS scheduler-selected destinations, per-destination route caching, NAT protocol handlers, connection tracking confirmation or notrack behavior, and the normal IP output path. Local-route returns deliberately use `NF_ACCEPT` so other stack processing can continue, while remote sends consume the skb and return `NF_STOLEN`.

## Risks
The code is sensitive to route-cache lifetime, RCU/reference-count choices, and device-down races. MTU handling must include all tunnel overhead; undercounting causes fragmentation or black-hole behavior. NAT paths must avoid unsafe local/loopback redirection and must make skbs writable before header edits. Conntrack interaction is subtle because some paths reset tracking, some update tracking, and tunnel paths may need to confirm tracking before encapsulation. Early-demux socket associations must be dropped when forwarding to remote destinations to avoid later local-output misuse.

## Test/Build Signals
Build coverage depends on `CONFIG_IP_VS`, `CONFIG_IP_VS_IPV6`, tunnel encapsulation options, and conntrack availability. Runtime signals include successful VS/NAT, VS/TUN, VS/DR, bypass, local-node, and ICMP flows for IPv4 and IPv6; PMTU/ICMP-too-big behavior; GSO packets through IPIP/GUE/GRE; and absence of route leaks or skb use-after-free issues under destination removal and device-down events.
