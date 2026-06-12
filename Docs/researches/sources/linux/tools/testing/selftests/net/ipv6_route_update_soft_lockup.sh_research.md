# Research: sources/linux/tools/testing/selftests/net/ipv6_route_update_soft_lockup.sh

## Purpose
This script attempts to reproduce an IPv6 route-update soft lockup by refreshing a large routing table while concurrent traffic flows through many nexthops.

## Important APIs and Data Structures
It creates source, router, and sink namespaces, a dense set of IPv6 nexthop addresses, sink loopback routes, and traffic driven by `iperf3`. Cleanup helpers terminate namespace processes by pattern, delete namespaces, and restore state. The script sets `kernel.softlockup_panic=1` so a lockup produces a kernel panic rather than a silent test hang.

## Control Flow
After checking for `iperf3` and a multicore machine, the script installs signal handlers, sets softlockup panic behavior, builds the topology, starts traffic, repeatedly updates routing entries or nexthop-related state, and relies on completion without kernel lockup as the pass condition. Timeout and interrupt handlers clean up and report failure or interruption.

## Dependencies
It depends on bash, `lib.sh`, iproute2, sysctl, `iperf3`, IPv6 routing/nexthop support, multiple CPU cores, and root privileges.

## Integration Points
The test targets the kernel IPv6 route update path under traffic pressure. It uses shared networking selftest namespace helpers but otherwise orchestrates its own stress workload.

## Risks
This is intentionally disruptive: enabling `kernel.softlockup_panic=1` can panic the host if the bug reproduces. It is timing- and machine-capacity-sensitive, and it skips on single-core systems or without `iperf3`.

## Test/Build Signals
There is no compile step. Skip signals occur for missing `iperf3` or insufficient cores. A clean run exits zero; timeout, command failure, or kernel panic indicates failure.
