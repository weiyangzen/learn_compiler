# Research: sources/linux/tools/testing/selftests/net/forwarding/pedit_l4port.sh

## Purpose
Tests `tc pedit` rewrites of TCP and UDP source and destination ports on forwarded traffic.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `test_udp_sport`, `test_udp_dport`, `test_tcp_sport`, `test_tcp_dport`
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`, `do_test_pedit_l4port_one`, `do_test_pedit_l4port`, `test_udp_sport`, `test_udp_dport`, `test_tcp_sport`, `test_tcp_dport`

## Control Flow
The script creates a routed H1-H2 topology, installs pedit filters for selected L4 port fields, generates UDP/TCP traffic, and checks capture counters for packets with rewritten ports before removing filters.

## Dependencies
- sources `lib.sh`, `tc_common.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`, `$MZ`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It uses `tc_common.sh` and the forwarding library result/counter helpers.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success requires traffic counters for the expected rewritten UDP/TCP sport or dport and no residual filter errors.
