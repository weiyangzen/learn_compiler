# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_multipath_nh.sh

## Purpose
This selftest validates weighted ECMP over GRE tunnel nexthops using the nexthop object API. It covers both IPv4 and IPv6 overlay routes sharing an IPv6 nexthop group whose members are GRE devices.

## Important APIs and Data Structures
The topology is similar to `gre_multipath.sh` but creates nexthop IDs 101 and 102 for `g1a` and `g1b`, group ID 103, and corresponding return-side IDs 201, 202, and 203. Routes use `nhid 103`/`203`. `multipath4_test` and `multipath6_test` update group weights through `ip nexthop replace`.

## Control Flow
Setup builds GRE tunnels, underlay VLAN paths, nexthop objects, IPv4 and IPv6 routes via nexthop groups, and `tc` counters. Ping tests validate both address families. Multipath tests set the relevant IPv4 or IPv6 hash policy, replace nexthop group weights for cases 1:1, 2:1, and 11:45, send UDP flows, evaluate counters with `multipath_eval`, then restore equal group membership.

## Dependencies
It sources `lib.sh` and requires GRE, VRFs, VLANs, nexthop object support in iproute2/kernel, `tc`, mausezahn, and sysctl helpers.

## Integration Points
The file exercises the nexthop object API as used by routes to GRE devices, including shared group behavior for IPv4 and IPv6 routes.

## Risks
The script uses `ip -6 nexthop add` for tunnel-device nexthops and `ip nexthop add` for the group; kernel support must align with this syntax. Counter-based distribution remains timing-sensitive.

## Test/Build Signals
Passing means GRE tunnel nexthop objects and weighted groups drive IPv4 and IPv6 route distribution correctly.
