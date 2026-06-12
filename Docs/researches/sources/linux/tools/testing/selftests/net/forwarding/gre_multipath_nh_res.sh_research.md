# Research: sources/linux/tools/testing/selftests/net/forwarding/gre_multipath_nh_res.sh

## Purpose
This selftest validates weighted ECMP over GRE tunnel nexthops using resilient nexthop groups. It checks IPv4 and IPv6 traffic distribution when group weights are changed on a resilient group.

## Important APIs and Data Structures
The topology and tests are close to `gre_multipath_nh.sh`, but group IDs 103 and 203 are created with `type resilient buckets 512 idle_timer 0`. `multipath4_test` and `multipath6_test` replace group weights using `type resilient`, send traffic, and restore equal resilient groups.

## Control Flow
Setup creates host routes, GRE tunnel pairs, VLAN underlay paths, resilient nexthop groups, routes by `nhid`, and ingress `tc` counters. `ping_ipv4` and `ping_ipv6` confirm connectivity. The multipath tests set the appropriate hash policy, update resilient group weights for ECMP and weighted cases, send UDP flow ranges, compare path counters with expected ratios, and restore sysctls.

## Dependencies
It sources `lib.sh` and requires GRE, nexthop resilient group support, VRFs, VLANs, `tc flower`, mausezahn, and `multipath_eval`.

## Integration Points
This test targets the resilient nexthop implementation for tunnel-device nexthops, a separate kernel path from ordinary nexthop groups.

## Risks
Resilient groups bucketize traffic, so very small or skewed flow samples may not match exact weights. Kernel and iproute2 must support resilient group replace syntax.

## Test/Build Signals
Passing means resilient nexthop groups over GRE tunnel devices honor configured weights for both IPv4 and IPv6 routes.
