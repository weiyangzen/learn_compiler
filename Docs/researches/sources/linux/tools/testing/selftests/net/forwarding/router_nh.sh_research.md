# Research: sources/linux/tools/testing/selftests/net/forwarding/router_nh.sh

## Purpose
This test validates simple routing via nexthop objects for IPv4 and IPv6. It proves that routes using `nhid` targets forward correctly across a two-host, one-router topology.

## Important APIs/Data Structures
`ALL_TESTS` contains IPv4 and IPv6 ping tests, and `NUM_NETIFS=4` supplies H1, router port 1, router port 2, and H2. The important function `routing_nh_obj` creates nexthop IDs and replaces routes with `nhid` references. `tc_common.sh` is sourced, and `rp2` receives a clsact qdisc for datapath observation compatibility.

## Control Flow
Setup creates host VRFs, assigns router addresses, installs nexthop-object routes, enables forwarding, waits, then runs pings from H1 to H2 for IPv4 and IPv6. Cleanup removes routes, qdisc state, addresses, and VRFs.

## Dependencies
The file sources `lib.sh` and `tc_common.sh`, and depends on `ip nexthop`, VRF support, IPv4/IPv6 forwarding, and ping utilities.

## Integration Points
It is the basic integration test for nexthop objects as route targets, preceding the more complex multipath nexthop tests. It verifies that both host VRF routes and router global/VRF routes interoperate with `nhid` references.

## Risks
Older iproute2 or kernels may lack nexthop object support. The test is mostly reachability-based, so it may not detect subtle accounting or offload issues. Route replacement order matters during cleanup.

## Test/Build Signals
Pass signals are successful `ping_test` and `ping6_test`. The script is interpreted and reports through `EXIT_STATUS`.
