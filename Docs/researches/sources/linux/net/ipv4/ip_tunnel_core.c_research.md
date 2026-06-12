# Research: sources/linux/net/ipv4/ip_tunnel_core.c

## Purpose
`ip_tunnel_core.c` provides tunnel-core primitives shared by IPv4 and IPv6 tunnel users. It emits outer IPv4 tunnel headers, pulls tunnel headers on receive, manages tunnel metadata replies, normalizes offload state, builds PMTU ICMP replies for bridged tunnels, registers lightweight tunnel encap handlers, parses netlink tunnel metadata options, and exposes tunnel protocol parsing helpers.

## Important APIs and Data Structures
- Transmit/receive helpers: `iptunnel_xmit()`, `__iptunnel_pull_header()`, `iptunnel_metadata_reply()`, `iptunnel_handle_offloads()`, and `skb_tunnel_check_pmtu()`.
- Lightweight tunnel setup: `ip_tun_build_state()`, `ip6_tun_build_state()`, fill/size/compare helpers, and `ip_tunnel_core_init()`.
- Metadata toggles and parsing: `ip_tunnel_need_metadata()`, `ip_tunnel_unneed_metadata()`, `ip_tunnel_parse_protocol()`, `ip_tunnel_header_ops`, `ip_tunnel_netlink_encap_parms()`, and `ip_tunnel_netlink_parms()`.
- Global encap op arrays: `iptun_encaps[]` and `ip6tun_encaps[]`.
- Core structures include `struct ip_tunnel_info`, `struct ip_tunnel_key`, `struct lwtunnel_state`, `struct metadata_dst`, `struct geneve_opt`, `struct vxlan_metadata`, and `struct erspan_metadata`.

## Control Flow
`iptunnel_xmit()` checks recursion depth, scrubs packets that cross network namespaces, installs the route dst, clears `IPCB`, pushes an IPv4 header, fills source/destination/protocol/TOS/TTL/DF/IPID, sends through `ip_local_out()`, and updates tunnel device stats.

Receive-side helpers pull fixed tunnel headers, infer inner protocol for Ethernet payloads, clear VLAN/hash/queue metadata, scrub cross-netns state, and fix offload state. `iptunnel_metadata_reply()` creates a TX metadata dst by reversing RX source and destination information.

PMTU support computes encapsulated MTU from `dst_mtu(encap_dst) - headroom`, updates skb PMTU state, and optionally rewrites the skb into an ICMP or ICMPv6 packet-too-big reply when the original packet is suitable for a reply.

Lightweight tunnel state parsing validates nested attributes, computes option length, allocates `lwtunnel_state`, fills IPv4 or IPv6 tunnel keys, parses only one option family at a time except multiple Geneve options, initializes dst cache for IPv4 lwt state, and serializes state back to netlink.

## Dependencies
This file depends on IPv4/IPv6 headers and checksums, ICMP/ICMPv6, netdevice recursion tracking, netfilter-facing IPv4 output through `ip_local_out()`, lightweight tunnel registration, netlink attribute parsing, dst cache, Geneve/VXLAN/ERSPAN metadata definitions, XFRM/tunnel flag helpers, and static keys.

## Integration Points
- `ip_tunnel.c` uses `iptunnel_xmit()` for final outer-header emission.
- UDP tunnel and lwtunnel users use `skb_tunnel_check_pmtu()` when bridge paths bypass normal IP forwarding PMTU handling.
- Route netlink uses `LWTUNNEL_ENCAP_IP` and `LWTUNNEL_ENCAP_IP6` ops registered by `ip_tunnel_core_init()`.
- Tunnel netdevice setup can use `ip_tunnel_header_ops` to infer inner protocol from skb network headers.
- Frontends parse common `IFLA_IPTUN_*` attributes through `ip_tunnel_netlink_parms()` and UDP encap attributes through `ip_tunnel_netlink_encap_parms()`.

## Risks
- `iptunnel_xmit()` must always balance recursion increments/decrements and route references; loop prevention depends on `IP_TUNNEL_RECURSION_LIMIT`.
- PMTU ICMP builders mutate the original skb into an error packet, so header pulls, trimming, checksums, and Ethernet header restoration must remain exact.
- Netlink option parsing enforces mutual exclusivity for VXLAN/ERSPAN and same-family Geneve options; relaxing that can break flow-key and metadata assumptions.
- LWT state comparison uses fixed key bytes plus option bytes, so padding or uninitialized fields can affect route equivalence.
- Metadata static-key reference counting must match users that need tunnel metadata fast paths.

## Test/Build Signals
- Build with IPv6, lightweight tunnels, Geneve, VXLAN, ERSPAN, dst cache, and tunnel metadata enabled.
- Runtime tests should cover lwtunnel route add/dump/compare for IPv4 and IPv6 encap, Geneve/VXLAN/ERSPAN option validation, PMTU replies for bridged IPv4/IPv6 payloads, GSO offload marking, tunnel header pull for Ethernet and raw payloads, and recursion-loop drops.
- Useful signals include successful `lwtunnel_encap_add_ops()` registration at IPv4 init and nonblank route dumps containing all configured tunnel attributes.
