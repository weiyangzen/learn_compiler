# Research: sources/linux/tools/testing/selftests/net/forwarding/router_mpath_nh.sh

## Purpose
This selftest validates IPv4 and IPv6 ECMP forwarding using nexthop objects. It checks weighted multipath distribution, 16-bit nexthop group syntax support, blackhole nexthop behavior, and nexthop statistics.

## Important APIs/Data Structures
The script uses `ALL_TESTS` for pings, `multipath_test`, `multipath16_test`, blackhole ping tests, and stats tests. It creates host VRFs, two router VRFs, nexthop IDs 101-106 and 201-206, and group nexthops such as 103 and 106. It sources `router_mpath_nh_lib.sh` for stats and 16-bit helpers.

## Control Flow
Setup builds an eight-interface H1-R1-R2-H2 topology, installs nexthop objects and routes, and enables forwarding. Multipath tests replace nexthop groups with different weights, generate UDP flows with mausezahn, and compare per-link traffic. Blackhole tests swap routes to blackhole nexthops/groups and expect pings to fail, then restore valid nexthops.

## Dependencies
It sources `lib.sh` and `router_mpath_nh_lib.sh`. It requires `ip nexthop`, mausezahn, VRF support, IPv4/IPv6 routing, and tc/stat helpers used by the library.

## Integration Points
The test exercises nexthop objects as route targets and validates that nexthop group changes immediately affect routed ECMP forwarding. It also integrates software/hardware nexthop stats through the shared library.

## Risks
Traffic distribution assertions are probabilistic and depend on hash behavior, flow variety, and timing. Nexthop hardware statistics may be unsupported or delayed. Blackhole group semantics can differ across iproute2/kernel versions.

## Test/Build Signals
Signals are ping pass/fail checks, multipath distribution `check_err` results, `log_test` from stats helpers, and final `EXIT_STATUS`. There is no build artifact.
