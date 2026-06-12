# Research: sources/linux/include/net/netfilter/ipv6/nf_dup_ipv6.h

## Purpose
This header declares the IPv6 packet duplication helper for netfilter.

## Important APIs and Data Structures
`nf_dup_ipv6()` takes a net namespace, skb, hook number, output interface, and IPv6 gateway address.

## Control Flow
Netfilter duplicate actions call it to clone an IPv6 skb and route the copy to the requested gateway/interface while original processing continues.

## Dependencies
It depends on IPv6 addresses, sk_buffs, net namespaces, and netdevice routing/output.

## Integration Points
It integrates nftables/iptables duplicate actions with IPv6 forwarding.

## Risks
The helper must avoid recursion and preserve original skb ownership. Gateway/interface selection must respect IPv6 routing rules and hook context.

## Test and Build Signals
Build signals are IPv6 netfilter duplication builds. Runtime signals include duplicated IPv6 packets emitted correctly and no interference with the original packet.
