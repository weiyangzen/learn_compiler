# Research: sources/linux/net/ipv4/ip_tunnel.c

## Purpose
`ip_tunnel.c` is the common IPv4 tunnel device implementation library. It manages per-net tunnel lookup tables, fallback and metadata tunnels, tunnel netdevice creation/update/deletion, receive decapsulation handoff, transmit encapsulation, PMTU handling, encapsulation ops registration, ioctl conversion, and rtnetlink shared helpers.

## Important APIs and Data Structures
- Lookup/lifecycle APIs: `ip_tunnel_lookup()`, `ip_tunnel_init_net()`, `ip_tunnel_delete_net()`, `ip_tunnel_newlink()`, `ip_tunnel_changelink()`, `ip_tunnel_dellink()`, `ip_tunnel_uninit()`, `ip_tunnel_setup()`, and `__ip_tunnel_init()`.
- Data path APIs: `ip_tunnel_rcv()`, `ip_tunnel_xmit()`, `ip_md_tunnel_xmit()`, and `ip_tunnel_md_udp_encap()`.
- Control APIs: `ip_tunnel_ctl()`, `ip_tunnel_siocdevprivate()`, `ip_tunnel_change_mtu()`, `__ip_tunnel_change_mtu()`, `ip_tunnel_get_link_net()`, and `ip_tunnel_get_iflink()`.
- Encap APIs: `ip_tunnel_encap_add_ops()`, `ip_tunnel_encap_del_ops()`, and `ip_tunnel_encap_setup()`.
- Core structures include `struct ip_tunnel`, `struct ip_tunnel_net`, `struct ip_tunnel_parm_kern`, `struct ip_tunnel_info`, `struct ip_tunnel_encap`, `struct tnl_ptk_info`, `struct metadata_dst`, `struct dst_cache`, and `gro_cells`.

## Control Flow
Tunnel lookup hashes on key and remote address, then searches exact local/remote/link matches, wildcard source matches, local-only or multicast cases, keyless fallback matches, collect-metadata tunnel, and finally the fallback netdevice. Key matching distinguishes packets with and without tunnel keys.

Creation flows allocate a netdevice from the caller's `rtnl_link_ops`, initialize private `struct ip_tunnel` parameters, register the device, bind it to an output device to derive MTU/headroom, add it to the hash table, and create one fallback device per namespace when enabled.

Receive flow in `ip_tunnel_rcv()` checks checksum and sequence flags, pulls/validates the inner header, performs ECN decapsulation, scrubs cross-netns packets, assigns the tunnel device, attaches metadata dst if present, updates stats, and injects the inner skb through GRO cells.

Transmit flow uses either metadata keys (`ip_md_tunnel_xmit()`) or configured tunnel parameters (`ip_tunnel_xmit()`). It derives destination, TOS, TTL, DF, flow key, optional UDP/GRE-style encap header, route/cache entry, PMTU feedback, headroom, and then calls `iptunnel_xmit()` from `ip_tunnel_core.c`.

Control flows share ioctl and rtnetlink mechanics: validate privileges, normalize keys/flags, detect duplicate tunnels, update hash membership, reset caches, adjust MTU/headroom, and unregister devices on delete.

## Dependencies
This file depends on IPv4 routing, XFRM policy, net namespaces/generic pernet storage, RTNL, netdevice registration, dst cache, GRO cells, ECN helpers, ICMP/ICMPv6 PMTU generation, tunnel metadata, lightweight encap ops, and optional IPv6 support for inner payload handling.

## Integration Points
- Protocol frontends such as IPIP and VTI use these helpers for device lifecycle and common data path behavior.
- `ip_tunnel_core.c` supplies `iptunnel_xmit()` and global encap ops arrays used by `ip_tunnel_encap_setup()`.
- Rtnetlink link ops delegate `newlink`, `changelink`, `dellink`, `get_link_net`, and MTU behavior here.
- Legacy `SIOC* TUNNEL` ioctls are converted to/from `struct ip_tunnel_parm`.
- Collect-metadata tunnels integrate with route/lwtunnel metadata and per-skb `ip_tunnel_info`.

## Risks
- Lookup precedence is complex; wildcard, keyless, collect-metadata, and fallback tunnels can shadow each other if matching rules change.
- PMTU handling must account for outer header, encap header, L2 header for Ethernet tunnel devices, inner IPv4 DF, and IPv6 minimum MTU.
- Route cache reuse is safe only for connected or metadata-compatible tunnel keys.
- Updating tunnel parameters requires removing and re-adding hash entries under RTNL to avoid stale lookup state.
- Cross-netns scrubbing, recursion avoidance, and self-route collision checks prevent packet leaks and transmit loops.

## Test/Build Signals
- Build with IP tunnel frontends, IPv6, XFRM, metadata dst, RTNL link ops, and optional UDP encap providers.
- Runtime tests should create/delete/change tunnels through both ioctl and rtnetlink, verify fallback devices, collect-metadata mode, duplicate detection, MTU clamping, key matching, wildcard local/remote matching, ECN error logging, and PMTU ICMP behavior.
- Packet tests should include IPv4 and IPv6 inner payloads, GSO/offload paths, self-route collision rejection, and per-net namespace teardown.
