# Research: sources/linux/tools/testing/selftests/net/forwarding/pedit_ip.sh

## Purpose
Tests `tc pedit` rewrites of IPv4 and IPv6 source and destination addresses on forwarded packets.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `ping_ipv6`, `test_ip4_src`, `test_ip4_dst`, `test_ip6_src`, `test_ip6_dst`
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`, `do_test_pedit_ip`, `do_test_pedit_ip6`, `do_test_pedit_ip4`, `test_ip4_src`, `test_ip4_dst`, `test_ip6_src`, `test_ip6_dst`

## Control Flow
The script builds a two-host routed topology, installs pedit filters for IPv4 or IPv6 address fields, sends traffic, and verifies that packets matching rewritten source/destination addresses are observed by `tc` capture rules.

## Dependencies
- sources `lib.sh`, `tc_common.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`, `$MZ`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps. It uses `tc_common.sh` plus common ping and capture helpers from `lib.sh`.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success is ping reachability plus packet counters showing the expected edited IPv4/IPv6 address fields.
