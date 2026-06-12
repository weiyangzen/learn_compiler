# Research: sources/linux/net/ipv6/netfilter/nf_socket_ipv6.c

## Purpose
This file implements slow-path IPv6 socket lookup support for netfilter socket matching. It maps incoming IPv6 TCP/UDP packets, including ICMPv6 errors that quote TCP/UDP packets, to local sockets.

## Important APIs/Data Structures
The exported API is `nf_sk_lookup_slow_v6(struct net *net, const struct sk_buff *skb, const struct net_device *indev)`. Internal helpers include `extract_icmp6_fields()` for parsing quoted inner IPv6/TCP/UDP headers and `nf_socket_get_sock_v6()` for protocol-specific lookup through TCP or UDP IPv6 hash tables.

## Control Flow
The slow lookup first calls `ipv6_find_hdr()` to locate the transport header and reject fragmented or incomplete packets. For TCP/UDP, it reads source and destination ports directly from the transport header. For ICMPv6, it parses the quoted inner IPv6 packet and extracts the original TCP/UDP tuple. If conntrack is enabled and the packet is a reply for an SNATed connection, the destination address/port are rewritten to the original tuple before socket lookup. Finally, TCP uses `inet6_lookup()` and UDP uses `udp6_lib_lookup()`.

## Dependencies
It depends on IPv6 extension-header parsing, TCP/UDP socket lookup tables, ICMPv6 headers, optional conntrack tuple state, and netfilter socket match infrastructure.

## Integration Points
The exported lookup function is consumed by netfilter socket matching and transparent proxy related code. It works with conntrack NAT state so socket matching remains useful after SNAT reply translation.

## Risks
Incomplete extension headers, fragments, malformed ICMPv6 quotes, and missing inner transport headers result in no socket. The function assumes `indev` is valid for interface-index-based lookups. Conntrack tuple rewriting must match reply directions precisely or socket matches can be false negative or false positive.

## Test/Build Signals
Signals include socket match behavior for IPv6 TCP and UDP, ICMPv6 error packet matching against quoted flows, SNAT reply matching when conntrack is enabled, rejection of fragmented first packets, and no crashes on truncated headers.
