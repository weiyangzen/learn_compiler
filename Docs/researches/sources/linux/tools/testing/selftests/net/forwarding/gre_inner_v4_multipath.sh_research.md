# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_inner_v4_multipath.sh

## Purpose
This selftest verifies weighted ECMP distribution for IPv4 traffic carried inside an IPv4 GRE tunnel when the underlay has multiple routes between GRE endpoints.

## Important APIs and Data Structures
The topology uses two hosts, four switch roles, GRE tunnel devices `g1` and `g2`, and two VLAN-separated underlay paths between SW2 and SW3. `multipath4_test` sets `net.ipv4.fib_multipath_hash_policy=2`, replaces the underlay route to the remote GRE endpoint with weighted nexthops, sends many IPv4 UDP flows, and evaluates path counters with `multipath_eval`.

## Control Flow
Setup creates host IPv4 networks, GRE endpoint routes, overlay routes through tunnel devices, underlay point-to-point links, VLAN subinterfaces for the two ECMP paths, and `tc flower` counters on `$ul32`. `ping_ipv4` verifies overlay reachability from `h1` to `h2`. `multipath_ipv4` runs ECMP and weighted cases 1:1, 2:1, and 11:45, restoring the route and sysctl after each case.

## Dependencies
It sources `lib.sh` and depends on GRE, VRFs, VLAN devices, `tc`, mausezahn, `multipath_eval`, and sysctl helpers.

## Integration Points
The file targets the interaction between GRE encapsulation, inner IPv4 flow hashing, and IPv4 underlay multipath routing.

## Risks
Distribution tests depend on enough flow entropy and accurate `tc` ingress counters. Hash policy 2 semantics must be available and consistent with the expected inner-flow behavior.

## Test/Build Signals
Passing means IPv4-over-GRE traffic distributes across underlay weighted ECMP according to configured nexthop weights.
