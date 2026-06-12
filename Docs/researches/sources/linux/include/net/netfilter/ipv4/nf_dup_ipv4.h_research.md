# Research: sources/linux/include/net/netfilter/ipv4/nf_dup_ipv4.h

## Purpose
This header declares the IPv4 packet duplication helper for netfilter.

## Important APIs and Data Structures
`nf_dup_ipv4()` takes a net namespace, skb, hook number, output interface, gateway address, and a route lookup callback.

## Control Flow
Netfilter targets call the helper to clone/route an IPv4 packet copy toward an alternate gateway or interface while the original hook processing continues.

## Dependencies
It depends on sk_buffs, IPv4 addresses, net namespace, netdevice output, and route lookup logic supplied by the caller.

## Integration Points
It integrates nftables/iptables duplicate-like actions with IPv4 routing.

## Risks
Duplication must avoid recursion loops and must route with the right hook context and gateway. The skb clone must not corrupt original packet ownership.

## Test and Build Signals
Build signals are IPv4 netfilter duplication modules. Runtime signals include duplicated packets leaving the chosen interface/gateway without disrupting originals.
