# Research: sources/linux/tools/testing/selftests/net/forwarding/router.sh

## Purpose
Tests basic router forwarding plus edge cases for multicast MAC mismatch and invalid or special source/destination addresses, including IPv4, IPv6, link-local, and multicast routing interactions.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `ping_ipv6`, `sip_in_class_e`, `mc_mac_mismatch`, `ipv4_sip_equal_dip`, `ipv6_sip_equal_dip`, `ipv4_dip_link_local`, `ipv4_sip_link_local`
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `router_create`, `router_destroy`, `start_mcd`, `kill_mcd`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`, `sip_in_class_e`, `create_mcast_sg`, `delete_mcast_sg`, `__mc_mac_mismatch`, `mc_mac_mismatch`, `ipv4_sip_equal_dip`
- important helpers include `start_mcd`, `kill_mcd`, `sip_in_class_e`, `create_mcast_sg`, `delete_mcast_sg`, `__mc_mac_mismatch`, `ipv4_sip_equal_dip`, `ipv6_sip_equal_dip`, `ipv4_dip_link_local`, and `ipv4_sip_link_local`

## Control Flow
Setup creates two host VRFs and a router with IPv4/IPv6 addresses, starts the multicast daemon, then runs ping reachability and crafted packet tests. Multicast helpers create/delete (S,G) routes and traffic helpers check whether packets with problematic MAC or IP combinations are forwarded, trapped, or dropped as expected.

## Dependencies
- sources `lib.sh`, `tc_common.sh`
- uses command/helper families `ip`, `tc`, `vrf_`, `ping_`, `$MZ`
- requires `smcrouted`/`smcroutectl` via `require_command`, plus `tc_common.sh` and mausezahn traffic generation

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success is normal IPv4/IPv6 ping reachability plus expected pass/drop behavior for the crafted multicast and special-address tests.
