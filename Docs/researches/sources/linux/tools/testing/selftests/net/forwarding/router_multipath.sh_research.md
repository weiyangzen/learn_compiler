# Research: sources/linux/tools/testing/selftests/net/forwarding/router_multipath.sh

## Purpose
This test validates traditional route-specified IPv4 and IPv6 ECMP forwarding without nexthop objects. It checks baseline reachability and weighted multipath distribution between two router-to-router links.

## Important APIs/Data Structures
The script uses `ALL_TESTS="ping_ipv4 ping_ipv6 multipath_test"` and `NUM_NETIFS=8`. It creates host VRFs, router VRFs, routes with multiple `nexthop via ... dev ... weight ...` clauses, and traffic generation through mausezahn over many UDP destination ports.

## Control Flow
Setup creates the H1-R1-R2-H2 topology, assigns link-local and global addresses, installs ECMP routes, and enables forwarding. `multipath4_test` and `multipath6_test` replace route weights, send UDP flows, inspect per-link counters, and restore balanced routes. Pings verify ordinary reachability before distribution checks.

## Dependencies
It sources `lib.sh` and depends on `ip route` ECMP syntax, mausezahn, VRF support, IPv4/IPv6 forwarding, and counter helpers.

## Integration Points
The file tests route-level multipath selection and weight handling independently of nexthop objects. It provides a baseline for comparing newer nexthop-object ECMP behavior.

## Risks
Distribution checks are probabilistic and can be affected by hash policy, flow count, or background traffic. IPv6 link-local next hops need correct device scoping. Weight updates must be fully applied before traffic generation starts.

## Test/Build Signals
Signals are ping success and ECMP distribution assertions from the multipath routines. The shell script has no build phase and exits through kselftest status.
