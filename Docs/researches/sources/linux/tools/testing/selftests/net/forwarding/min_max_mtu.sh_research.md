# Research: sources/linux/tools/testing/selftests/net/forwarding/min_max_mtu.sh

## Purpose
Tests device minimum and maximum MTU limits across a host link, switch port, and VLAN devices, including both configuration acceptance/rejection and IPv4/IPv6 traffic behavior near the limits.

## Important APIs/Data Structures
- `ALL_TESTS`: `ping_ipv4`, `ping_ipv6`, `max_mtu_config_test`, `max_mtu_traffic_test`, `min_mtu_config_test`, `min_mtu_traffic_test`
- functions: `h1_create`, `h1_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`, `min_max_mtu_get_if`, `ensure_compatible_min_max_mtu`, `mtu_set_if`, `mtu_set_all_if`, `mtu_restore_all_if`, `mtu_test_ping4`, `mtu_test_ping6`, `max_mtu_config_test`, `max_mtu_traffic_test`, `min_mtu_config_test`
- important helpers include `min_max_mtu_get_if`, `ensure_compatible_min_max_mtu`, `mtu_set_if`, `mtu_set_all_if`, `mtu_restore_all_if`, `mtu_test_ping4`, and `mtu_test_ping6`

## Control Flow
Setup creates H1 with VLAN 10 and a switch-side VLAN. Helpers read min/max MTU from sysfs or `ip`, ensure all devices have compatible limits, set MTUs across devices, run IPv4/IPv6 pings at chosen sizes, restore defaults, and execute max/min configuration and traffic tests.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `vlan_`, `vrf_`, `simple_if_`, `ping_`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Expected success is rejection of out-of-range MTUs, acceptance of boundary MTUs, and ping success/failure aligned with the configured MTU.
