# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_multipath.sh

## Purpose
This selftest validates weighted ECMP when an IPv4 route forwards traffic to two GRE tunnel devices directly. Unlike the inner-underlay tests, the multipath route itself points at `g1a` and `g1b`.

## Important APIs and Data Structures
The topology has two hosts, two switch VRFs, two GRE tunnels per direction, and two VLAN underlay paths. `multipath4_test` replaces the overlay route on SW1 with two tunnel nexthops and weights, sends UDP traffic from `h1` to `h2`, reads VLAN counters on `$ul2`, and calls `multipath_eval`.

## Control Flow
Setup creates host routes, two local GRE tunnels `g1a`/`g1b`, two remote GRE tunnels `g2a`/`g2b`, endpoint routes through VLAN underlay links, and return multipath routes. `ping_ipv4` checks connectivity. `multipath_ipv4` sets IPv4 hash policy 1 and tests 1:1, 2:1, and 11:45 weighted multipath, restoring the route and sysctl after each run.

## Dependencies
It sources `lib.sh` and requires GRE support, VRFs, VLAN subinterfaces, `tc flower`, mausezahn, and `multipath_eval`.

## Integration Points
The script exercises route nexthops that are tunnel devices, validating multipath selection before GRE encapsulation rather than on an intermediate underlay route.

## Risks
Path counters are inferred from VLAN ingress rules; any offload or packet coalescing that bypasses those counters can distort ratios. Route replacement must preserve tunnel reachability.

## Test/Build Signals
Passing means weighted ECMP over multiple GRE tunnel nexthops produces expected traffic ratios.
