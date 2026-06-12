# Research: sources/linux/net/netfilter/xt_pkttype.c

## Purpose
`xt_pkttype.c` implements the `pkttype` match, filtering packets by link-layer packet type such as host, broadcast, multicast, or otherhost.

## Important APIs/data structures
The match consumes `struct xt_pkttype_info`, containing packet type and inversion flag. `pkttype_mt()` compares `skb->pkt_type`, and `pkttype_mt_reg` registers an `NFPROTO_UNSPEC` match.

## Control flow
Packet matching directly compares the skb packet type with the configured type and applies inversion. There is no private allocation.

## Dependencies
Dependencies include x_tables and skbuff packet type metadata.

## Integration points
Aliases `ipt_pkttype` and `ip6t_pkttype` expose the module. It integrates layer-2 packet classification into iptables rules.

## Risks
Packet type is device and hook dependent and may be normalized by drivers or stack paths. It is not equivalent to protocol-level multicast or broadcast address tests.

## Test/build signals
Build requires xtables. Tests should exercise host, broadcast, multicast, and otherhost types, inversion, IPv4/IPv6 aliases, and devices that do not set distinct packet types.
