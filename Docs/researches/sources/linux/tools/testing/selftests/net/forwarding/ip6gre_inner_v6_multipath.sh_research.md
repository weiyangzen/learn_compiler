# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_inner_v6_multipath.sh

## Purpose
Tests IPv6 inner-flow hashing over IPv6 GRE outer tunnels in a multipath topology, validating that distinct IPv6 flows exercise multiple GRE underlay next hops.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv6`, `multipath_ipv6`
- functions: `h1_create`, `h1_destroy`, `sw1_create`, `sw1_destroy`, `sw2_create`, `sw2_destroy`, `sw3_create`, `sw3_destroy`, `sw4_create`, `sw4_destroy`, `h2_create`, `h2_destroy`, `setup_prepare`, `cleanup`, `multipath6_test`, `ping_ipv6`, `multipath_ipv6`

## Control Flow
The script builds a ten-interface H1-SW1-SW2/SW3-SW4-H2 topology, configures IPv6 GRE tunnels and ECMP routes, generates IPv6 flow variations, checks per-path counters, and tears down the topology through the registered cleanup trap.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `tc`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`, `ping_`, `$MZ`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It is standalone but uses common `lib.sh` route, VRF, ping, and multipath helpers.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success requires `ping_ipv6` reachability and `multipath6_test`/`multipath_eval` evidence that traffic is balanced across expected paths.
