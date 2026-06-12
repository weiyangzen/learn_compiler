# Research: sources/linux/net/ipv6/ip6_tunnel.c

## Purpose
This module implements the `ip6tnl` IPv6 tunnel netdevice for IPv6, IPv4, and optional MPLS payloads over IPv6, including tunnel lookup, receive decapsulation, transmit encapsulation, ioctl/netlink configuration, per-net fallback devices, and protocol registration.

## Important APIs/data structures
- `struct ip6_tnl_net` stores per-netns fallback, wildcard, endpoint-hashed, and collect-metadata tunnels.
- `ip6_tnl_lookup()`, `ip6_tnl_bucket()`, `ip6_tnl_link()`, and `ip6_tnl_unlink()` maintain RCU-visible tunnel lookup tables keyed by local/remote IPv6 address and link.
- `ip6_tnl_rcv()`, `ipxip6_rcv()`, `ip4ip6_rcv()`, `ip6ip6_rcv()`, and `mplsip6_rcv()` decapsulate protocol-specific payloads.
- `ip6_tnl_xmit()`, `ipxip6_tnl_xmit()`, and `ip6_tnl_start_xmit()` route, validate, encapsulate, and send tunneled packets.
- `ip6_tnl_encap_add_ops()`, `ip6_tnl_encap_del_ops()`, and `ip6_tnl_encap_setup()` expose pluggable tunnel encapsulation operations.
- `ip6_link_ops`, `ip6_tnl_netdev_ops`, and `xfrm6_tunnel` handlers integrate with rtnetlink, netdevice, and IPv6 tunnel protocol dispatch.

## Control flow
At module init, per-net state, XFRM tunnel handlers for IPv4-in-IPv6, IPv6-in-IPv6, optional MPLS-in-IPv6, and rtnetlink link operations are registered. Each net namespace with fallback tunnels gets `ip6tnl0`; additional devices are created via netlink or legacy ioctls and linked into address-hash tables.

Receive starts from an XFRM tunnel handler, looks up a matching configured tunnel or fallback, checks protocol and inbound XFRM policy, verifies local/remote address capability, pulls the outer IPv6 header, optionally builds metadata dst state, handles checksum/sequence flags, copies DSCP and validates ECN, scrubs the skb, updates stats, and hands it to GRO cells. Transmit starts at `ndo_start_xmit`, classifies inner protocol, derives flow information from static parameters, collect metadata, neighbor/route state, or inner headers, applies tunnel encapsulation limit logic, route/XFRM lookup, PMTU checks, headroom expansion, optional UDP/GUE/FOU-style encapsulation, outer IPv6 header construction, and `ip6tunnel_xmit()`.

## Dependencies
The module depends on IPv6 routing, XFRM tunnel registration, netdevice/rtnetlink, tunnel metadata, dst cache, GRO cells, netfilter IPv6 headers, ICMP/ICMPv6 error reporting, DSCP/ECN helpers, MPLS feature gating, and generic IP tunnel encapsulation helpers.

## Integration points
Userspace controls tunnels through `ip link` rtnetlink attributes (`IFLA_IPTUN_*`) and legacy `SIOC* TUNNEL` ioctls. The module exports helpers used by VTI, UDP tunnel code, and other tunnel encapsulation modules. The receive side plugs into the IPv6 tunnel demux through `xfrm6_tunnel_register`; the transmit side uses IPv6 route/XFRM lookup and final IPv6 output. Collect-metadata mode integrates with tc/OVS-style tunnel metadata.

## Risks
Tunnel lookup and updates rely on RTNL plus RCU ordering; changing endpoints requires unlink, synchronize, relink. Encapsulation limit parsing walks extension headers and must avoid overrun or fragmented-header ambiguity. PMTU accounting subtracts Ethernet, tunnel, outer IPv6, optional encap-limit, and pluggable encapsulation lengths; mistakes can cause blackholes or oversized packets. Local routing loop detection, address capability checks, ECN corruption handling, and collect-metadata constraints are important correctness and security gates.

## Test/build signals
Build as built-in and module with IPv6 tunnel support, XFRM, MPLS on/off, and tunnel encapsulation providers. Runtime tests should cover `ip6tnl0`, named tunnels, wildcard endpoints, link-bound tunnels, collect-metadata mode, IPv4/IPv6/MPLS payloads, DSCP/ECN copy flags, flowlabel/tclass/fwmask flags, PMTU errors, encapsulation limit expiry, route loop rejection, netns teardown, rtnetlink dump/fill, and legacy ioctl configuration.
