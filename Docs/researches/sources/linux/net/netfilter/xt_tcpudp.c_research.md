# Research: sources/linux/net/netfilter/xt_tcpudp.c

## Purpose
`xt_tcpudp.c` implements common protocol matches for TCP, UDP, UDP-Lite, ICMP, and ICMPv6.

## Important APIs/data structures
The module consumes `struct xt_tcp`, `struct xt_udp`, `struct ipt_icmp`, and `struct ip6t_icmp`. Helpers include `port_match()`, `tcp_find_option()`, `tcp_mt()`, `udp_mt()`, `icmp_match()`, and `icmp6_match()`. `tcpudp_mt_reg[]` registers all protocol/family entries.

## Control flow
Checkentry functions reject unknown inversion flags. TCP matching rejects dangerous fragments, reads the TCP header, checks port ranges, TCP flags, and optional option presence. UDP/UDP-Lite matching checks port ranges. ICMP/ICMPv6 matching checks type/code ranges. Truncated headers set `par->hotdrop`.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 iptables headers, TCP/UDP/ICMP headers, skbuff header access, and protocol constants.

## Integration points
Aliases expose tcp, udp, and ICMP modules for IPv4 and IPv6. This file is a foundational match provider for ordinary iptables rules.

## Risks
Fragment and tinygram handling are security-sensitive, especially TCP offset 1. TCP option scanning must avoid infinite loops on malformed options. ICMPv4 and ICMPv6 wildcard/range semantics differ.

## Test/build signals
Build requires common protocol headers and xtables. Tests should cover TCP ports/flags/options/fragments, UDP and UDP-Lite ports, ICMP and ICMPv6 ranges, invalid invflags, hotdrop on truncation, and IPv4/IPv6 registrations.
