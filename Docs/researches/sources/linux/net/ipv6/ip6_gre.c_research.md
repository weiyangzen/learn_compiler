# Research: sources/linux/net/ipv6/ip6_gre.c

## Purpose
`ip6_gre.c` implements GRE, GRE tap, and ERSPAN tunneling over IPv6. It provides packet receive/error handlers for IPv6 GRE protocol, netdevice transmit paths, tunnel lookup and registration, rtnetlink link operations, ioctl compatibility, per-net fallback tunnels, and module lifecycle.

## Important APIs/Data Structures
Per-net tunnel state is `struct ip6gre_net`, with four tunnel hash tables for remote/local wildcard priority, collect-metadata GRE and ERSPAN tunnel pointers, and the fallback `ip6gre0` device. Tunnel devices use `struct ip6_tnl` from shared IPv6 tunnel infrastructure.

Key functions include `ip6gre_tunnel_lookup()`, `ip6gre_tunnel_link()`, `ip6gre_tunnel_unlink()`, `ip6gre_tunnel_locate()`, `ip6gre_err()`, `gre_rcv()`, `ip6gre_rcv()`, `ip6erspan_rcv()`, `ip6gre_tunnel_xmit()`, `ip6erspan_tunnel_xmit()`, `ip6gre_newlink()`, `ip6gre_changelink()`, `ip6erspan_newlink()`, and module init/exit. Rtnetlink ops are registered for `ip6gre`, `ip6gretap`, and `ip6erspan`.

## Control Flow
Receive starts at the IPv6 GRE protocol handler `gre_rcv()`, which parses GRE headers, pulls the tunnel header, dispatches ERSPAN packets to `ip6erspan_rcv()`, and regular GRE packets to `ip6gre_rcv()`. Tunnel lookup checks exact remote/local/key, remote-only, local-only, wildcard, collect-metadata, and fallback devices, with candidate scoring for link and device type.

Transmit starts from netdevice `ndo_start_xmit`. `ip6gre_tunnel_xmit()` classifies payload protocol and prepares IPv4, IPv6, or other flows before calling `__gre6_xmit()` to push GRE headers and `ip6_tnl_xmit()` to emit the outer IPv6 packet. ERSPAN transmit validates/constructs ERSPAN metadata, handles truncation, pushes ERSPAN and GRE headers, and then calls `ip6_tnl_xmit()`.

Link creation parses rtnetlink attributes into `struct __ip6_tnl_parm`, validates GRE/ERSPAN constraints, registers the netdevice, configures header lengths, MTU/headroom, flow templates, collect-metadata state, and hash-table membership. Change paths unlink, update parameters/encap, reconfigure, and relink.

## Dependencies
The file depends on shared GRE helpers, IPv6 tunnel helpers, ERSPAN helpers, rtnetlink, netdevice operations, dst cache, GRO cells, ICMP/ICMPv6 error helpers, metadata dst/tunnel info, xmit offload helpers, and per-net generic storage.

## Integration Points
The module registers an `inet6_protocol` handler for `IPPROTO_GRE`, per-net tunnel state, and three rtnetlink link kinds. It calls shared `ip6_tnl_rcv()`/`ip6_tnl_xmit()` for tunnel receive/transmit semantics and exposes legacy private ioctls for tunnel management.

## Risks
Tunnel lookup priority and collect-metadata fallback determine which device receives a packet; incorrect ordering can misdeliver traffic. ERSPAN has strict flag, key, version, index, direction, and hardware-id constraints. Header-length/MTU calculations must account for IPv6, GRE, optional encapsulation, ERSPAN, Ethernet, and encapsulation-limit overhead. Receive paths must preserve metadata when skb headers are pulled or uncloned.

## Test/Build Signals
Build signals include module compilation with IPv6 tunnel, GRE, rtnetlink, and ERSPAN support. Runtime signals include creating `ip6gre`, `ip6gretap`, and `ip6erspan` links; collect-metadata mode; IPv4/IPv6/other payload transmit; GRE receive lookup by key/address; ERSPAN v1/v2 metadata; PMTU and redirect error handling; ioctl add/change/delete; and per-net fallback cleanup.
