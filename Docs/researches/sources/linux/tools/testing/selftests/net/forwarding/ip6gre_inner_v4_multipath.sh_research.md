# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_inner_v4_multipath.sh

## Purpose
Tests IPv4 inner-flow hashing over IPv6 GRE outer tunnels in a multipath topology, ensuring varied IPv4 flows are distributed across underlay next hops.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `multipath_ipv4`
- functions: `h1_create`, `h1_destroy`, `sw1_create`, `sw1_destroy`, `sw2_create`, `sw2_destroy`, `sw3_create`, `sw3_destroy`, `sw4_create`, `sw4_destroy`, `h2_create`, `h2_destroy`, `setup_prepare`, `cleanup`, `multipath4_test`, `ping_ipv4`, `multipath_ipv4`

## Control Flow
The script builds a ten-interface topology with H1, H2, and four switch roles, creates multiple IPv6 GRE tunnel paths, installs multipath routes, then sends IPv4 traffic patterns and evaluates distribution with packet counters. Cleanup removes routes, GRE devices, addresses, VRFs, and forwarding state.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `tc`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`, `ping_`, `$MZ`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It is a standalone multipath scenario rather than a thin wrapper over `ip6gre_lib.sh`.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success requires `ping_ipv4` reachability and `multipath4_test`/counter evaluation showing packets on the expected ECMP legs within tolerated bounds.
