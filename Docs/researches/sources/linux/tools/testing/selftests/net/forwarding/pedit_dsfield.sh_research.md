# Research: sources/linux/tools/testing/selftests/net/forwarding/pedit_dsfield.sh

## Purpose
Tests `tc pedit` modification of IPv4 and IPv6 DS field bits, covering full DS field, DSCP-only, ECN-only, and combined DSCP/ECN edits.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `ping_ipv6`, `test_ip_dsfield`, `test_ip_dscp`, `test_ip_ecn`, `test_ip_dscp_ecn`, `test_ip6_dsfield`, `test_ip6_dscp`, `test_ip6_ecn`
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`, `do_test_pedit_dsfield_common`, `do_test_pedit_dsfield`, `do_test_ip_dsfield`, `test_ip_dsfield`, `do_test_ip_dscp`, `test_ip_dscp`, `do_test_ip_ecn`, `test_ip_ecn`

## Control Flow
Setup creates two routed hosts through a switch. Tests install ingress or egress `tc` filters with pedit actions, send IPv4/IPv6 traffic, capture DSCP/ECN-marked packets with `tc` counters, and verify the rewritten values before removing filters.

## Dependencies
- sources `lib.sh`, `tc_common.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`, `$MZ`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It depends on `tc_common.sh` for classifier/counter helpers.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success requires baseline ping reachability and `dscp_capture`/counter checks matching the expected rewritten DS field values.
