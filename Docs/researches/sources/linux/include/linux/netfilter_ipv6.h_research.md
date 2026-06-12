# Research: sources/linux/include/linux/netfilter_ipv6.h

## Purpose
Declares IPv6-specific netfilter helper interfaces for checksum validation, rerouting, route lookup, route comparison, and queue route saving.

## Important APIs/Data Structures
`nf_ipv6_ops` is an RCU-published operations table containing checksum, route, route-save, reroute, and route equality callbacks. Inline wrappers include `nf_ip6_checksum()`, `nf_ip6_route()`, `nf_ip6_route_me_harder()`, `nf_ip6_route_me_harder_reason()`, `nf_ip6_saveroute()`, and `nf_ip6_route_eku`.

## Control Flow
Callers use wrapper functions that dereference `nf_ipv6_ops` under RCU. If IPv6 support is absent or the ops table is not installed, wrappers return errors or conservative defaults. NAT/mangle code reroutes packets after IPv6 header changes.

## Dependencies
Includes UAPI IPv6 netfilter definitions and uses RCU, dst, flow, skb, sock, and net namespace types through consumers.

## Integration Points
Used by IPv6 netfilter hooks, NAT/mangle transformations, queue reinjection, and ip6tables.

## Risks
The operations table is optional and RCU-protected; callers must tolerate `-EHOSTUNREACH`/false results. IPv6 route state includes extension headers and XFRM behavior, making reroute correctness sensitive after header mutation.

## Test/Build Signals
Build with IPv6 enabled and disabled/stubbed paths. Runtime tests should cover checksum verification, IPv6 NAT reroute, queued packet route save/restore, and module unload/lifetime around `nf_ipv6_ops`.
