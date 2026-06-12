# Research: sources/linux/include/net/ip6_route.h

## Purpose
This header exposes the IPv6 route lookup, route update, PMTU, redirect, fragmentation, and neighbor-facing route helper API. It sits above `ip6_fib.h` and provides route lookup flags, router advertisement route-option layout, MTU helpers, and route object convenience wrappers.

## Important APIs and Data Structures
- `struct route_info` describes the IPv6 route information option layout, including prefix length, preference bits, lifetime, and variable prefix payload.
- `RT6_LOOKUP_F_*` flags control strict interface matching, reachability, source address preference, link-state ignoring, and no-reference lookup behavior.
- Lookup APIs include `ip6_route_input_lookup`, `ip6_route_output_flags`, `ip6_route_lookup`, `rt6_lookup`, `ip6_pol_route`, and `fib6_rule_lookup` through the FIB header.
- Route mutation APIs include `ip6_route_add`, `ip6_ins_rt`, `ip6_del_rt`, default-router helpers, prefix source removal, MTU sync, and device up/down synchronization helpers.
- Inline helpers translate source preference flags, test strict destinations, release route references conditionally, store dst cache information in sockets, classify unicast/anycast destinations, compute MTU, and compare duplicate nexthops.

## Control Flow
Input packets call `ip6_route_input` and eventually lookup a `dst_entry` with flow, device, skb, and flags. Output paths use `ip6_route_output_flags` or `rt6_lookup`, then store route cache state in the socket with a cookie. Route changes flow through `fib6_config` into add/insert/delete APIs. PMTU and redirect notifications update route exceptions and cached dst state.

## Dependencies
The header depends on address configuration, flow structures, IPv6 FIB internals, sockets, lightweight tunnels, IPv4/IPv6 UAPI headers, routes, and nexthop infrastructure. It uses VRF/l3mdev helpers and lwtunnel headroom when choosing source addresses and MTU.

## Integration Points
It integrates IPv6 routing with sockets, neighbor discovery, ICMPv6 PMTU/redirect handling, device notifier paths, route dumping, uncached route lists, and IPv6 fragmentation through `ip6_fragment`. It bridges route entries to `skb_dst`, socket destination caches, and nexthop/lwtunnel selection.

## Risks
`ip6_route_get_saddr` must handle VRF/l3mdev matching correctly or it can choose a source address from the wrong routing domain. `ip6_rt_put_flags` has special no-ref semantics and can leak or double release if flags are misused. MTU helpers subtract lwtunnel headroom, so incorrect tunnel state can produce invalid packet sizing.

## Test and Build Signals
Build with and without IPv6 enabled to validate `-EAFNOSUPPORT` stubs. Runtime signals include route output/input lookup, Router Advertisement route reception, default router add/purge, PMTU update paths, redirects, multipath hashing, VRF source address selection, and fragmentation fallback.
