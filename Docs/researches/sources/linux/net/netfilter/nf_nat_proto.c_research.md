# Research: sources/linux/net/netfilter/nf_nat_proto.c

## Purpose
`nf_nat_proto.c` contains protocol-specific packet manipulation and IPv4/IPv6 NAT hook wrappers. It rewrites IP addresses, L4 ports/identifiers, recalculates checksums, translates ICMP/ICMPv6 error payloads, repairs routes/XFRM state after NAT, and registers NAT hooks for IPv4, IPv6, and inet nftables users.

## Important APIs/data structures
- `nf_nat_manip_pkt()` is the generic packet rewrite entry point.
- `nf_nat_csum_recalc()` recalculates TCP/UDP checksums after helper payload size changes.
- `nf_nat_icmp_reply_translation()` and `nf_nat_icmpv6_reply_translation()` translate related error packets.
- `nf_nat_ipv4_register_fn()`, `nf_nat_ipv6_register_fn()`, and `nf_nat_inet_register_fn()` register user NAT hooks.
- Static `nf_nat_ipv4_ops` and `nf_nat_ipv6_ops` define protocol hook wrappers and priorities.

## Control flow
Packet manipulation inverts the opposite conntrack tuple to get the target visible tuple, dispatches by L3 family, updates transport protocol fields first, then updates IPv4 checksum/address or IPv6 address. TCP, UDP, SCTP, ICMP, ICMPv6, and GRE each have specialized handling. ICMP error translation rewrites the embedded packet in the opposite manipulation direction, recomputes the ICMP checksum, then rewrites the outer header.

IPv4 and IPv6 hook wrappers detect related ICMP errors, call generic `nf_nat_inet_fn()`, and perform route or XFRM repair when NAT changes destination/source information. Local-in hooks orphan early-demux sockets when source address or port changed. Pre-routing hooks drop cached dst when destination changed.

## Dependencies
The file depends on conntrack tuple/status APIs, NAT core generic hook functions, IPv4/IPv6 checksum and routing helpers, XFRM, SCTP checksum support, GRE/PPTP definitions, ICMP/ICMPv6 parsing, and nftables inet NAT configuration.

## Integration points
`nf_nat_core.c` calls `nf_nat_manip_pkt()` through `nf_nat_packet()`. NAT targets and nftables NAT expressions register through the exported family register functions. NAT helpers call `nf_nat_csum_recalc()`. OVS NAT calls the ICMP translation helpers.

## Risks
Partial headers in embedded ICMP payloads allow only limited L4 checksum updates; code must preserve correctness when checksums are not fully present. IPv6 extension header parsing and fragments require conservative behavior. Route and XFRM recalculation after NAT is necessary to avoid stale dsts but can drop packets on failure. Early-demux socket orphaning is required when NAT invalidates socket selection.

## Test/build signals
Build coverage should include IPv4, IPv6, XFRM, SCTP, GRE/PPTP, and inet nftables NAT. Runtime tests should verify SNAT/DNAT for TCP/UDP/SCTP/ICMP, ICMP and ICMPv6 error translation, local-output reroute, pre-routing dst drop, local-in socket orphaning, and helper checksum recalculation.
