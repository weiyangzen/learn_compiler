# Research: sources/linux/tools/testing/selftests/net/forwarding/router_mpath_nh_res.sh

## Purpose
This selftest validates resilient nexthop groups for IPv4 and IPv6 ECMP forwarding. It covers baseline connectivity, resilient bucket ECMP traffic distribution, weighted group changes with different idle timers, 16-bit group support, and nexthop statistics.

## Important APIs/Data Structures
The script creates the same H1-R1-R2-H2 topology as the regular nexthop ECMP test but uses `ip nexthop ... type resilient buckets 512 idle_timer ...`. Key group IDs are 103/106 on R1 and 203/206 on R2, with member nexthops 101/102 and 104/105. It sources `router_mpath_nh_lib.sh` for statistics and group syntax probes.

## Control Flow
Setup creates VRFs, addresses, nexthops, routes, and forwarding. `multipath4_test` and `multipath6_l4_test` send many UDP flows and inspect distribution over the two router links. `multipath_test` changes group weights and idle timers to exercise resilient bucket rebalance behavior. Stats tests are delegated to the shared library.

## Dependencies
It depends on `lib.sh`, `router_mpath_nh_lib.sh`, `ip nexthop` resilient group support, mausezahn, VRFs, and IPv4/IPv6 forwarding.

## Integration Points
The script integrates resilient nexthop buckets with route lookup, link accounting, and optional hardware statistics. It is focused on preserving flow-to-bucket behavior while allowing controlled group weight changes.

## Risks
Resilient hashing behavior is timing-sensitive when idle timers are involved. Traffic distribution thresholds can be sensitive to mausezahn flow generation and hash seed behavior. Older kernels or iproute2 builds may not support resilient nexthop features.

## Test/Build Signals
Pass/fail signals come from ping checks, ECMP distribution checks, 16-bit group checks, and nexthop stats logs. The script is shell-only and exits with kselftest `EXIT_STATUS`.
