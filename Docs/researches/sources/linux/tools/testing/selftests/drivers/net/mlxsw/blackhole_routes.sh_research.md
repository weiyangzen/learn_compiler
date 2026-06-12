# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/blackhole_routes.sh

## Purpose
This mlxsw forwarding selftest verifies that IPv4 and IPv6 blackhole routes are offloaded and that matching packets are dropped by the ASIC rather than trapped to the kernel.

## Important APIs and Data Structures
The script uses four interfaces as two VRF hosts and two router ports. It installs blackhole routes, ingress TC flower filters with `skip_hw` as trap detectors, and uses forwarding harness helpers such as `busywait`, `wait_for_offload`, `ping_do`, `tc_check_packets`, and `log_test`.

## Control Flow
Setup configures H1 and H2 with IPv4/IPv6 addresses and default routes through router ports, enables forwarding, and brings router ports up. Baseline ping tests verify connectivity. Blackhole tests add a blackhole route, wait until the route is marked offloaded, send ping traffic that should fail, and assert that the software-only TC filter did not count packets, proving the ASIC dropped them.

## Dependencies
The test depends on mlxsw-capable forwarding hardware, four `NETIFS`, the generic forwarding shell library, TC flower, route offload reporting, VRF setup, and IPv4/IPv6 ping tools.

## Integration Points
It validates Linux route offload state, mlxsw ASIC blackhole behavior, kernel forwarding path avoidance, and TC software filter observability.

## Risks
The test assumes `wait_for_offload` accurately detects route offload and that the TC `skip_hw` filter would count trapped packets if the ASIC did not drop them. Timeouts are configurable through `TIMEOUT` and may need adjustment on slow systems.

## Test and Build Signals
Pass signals are successful baseline pings, offloaded blackhole routes, failed pings after blackhole installation, and zero packets counted by the software trap filter. The script exits with the forwarding harness status.
