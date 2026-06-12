# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_inner_v6_multipath.sh

## Purpose
This selftest verifies weighted ECMP distribution for IPv6 traffic carried inside an IPv4 GRE tunnel when the IPv4 underlay has multiple routes between GRE endpoints.

## Important APIs and Data Structures
The topology mirrors the IPv4 inner test but hosts carry IPv6 overlay addresses. GRE endpoints remain IPv4 (`192.0.2.65` and `192.0.2.66`), and SW2 routes to the remote endpoint through two VLAN subinterfaces. `multipath6_test` varies IPv6 source and destination ranges, observes `tc` counters on VLAN 111 and 222, and evaluates distribution with `multipath_eval`.

## Control Flow
Setup configures IPv6 host networks, IPv4 GRE underlay addresses, tunnel devices `g1`/`g2`, IPv6 overlay routes over GRE, and IPv4 underlay multipath routes. `ping_ipv6` validates reachability. `multipath_ipv6` sets IPv4 multipath hash policy 2, applies weighted IPv4 nexthops for the GRE endpoint route, sends IPv6 UDP traffic through the GRE tunnel, checks expected ratios, and restores route/sysctl state.

## Dependencies
It sources `lib.sh` and needs GRE over IPv4, IPv6 forwarding through GRE, VRFs, VLANs, `tc`, mausezahn IPv6 generation, and sysctl helpers.

## Integration Points
It specifically exercises inner IPv6 hash extraction for IPv4 GRE underlay ECMP.

## Risks
Despite testing IPv6 overlay traffic, the controlling hash sysctl is IPv4 because the underlay route is IPv4. Incorrect assumptions about this boundary would invalidate the test. Counter timing and flow entropy affect reliability.

## Test/Build Signals
Passing means IPv6-over-IPv4-GRE traffic uses inner IPv6 fields to distribute over weighted IPv4 underlay ECMP as expected.
