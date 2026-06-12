# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472_ipv6.sh

## Purpose
Runs the IPv6-underlay VLAN-aware VXLAN bridge test on UDP port 8472 with only IPv4 and IPv6 ping coverage.

## Important APIs/data structures
The wrapper sets `VXPORT=8472`, sets `ALL_TESTS` to `ping_ipv4` and `ping_ipv6`, and sources `vxlan_bridge_1q_ipv6.sh`. Devices, functions, and cleanup come from the base script.

## Control flow
The wrapper relies on shell variable inheritance into the sourced base file. The base script immediately builds its topology, waits for setup, and runs the reduced test set.

## Dependencies
It inherits `vxlan_bridge_1q_ipv6.sh` dependencies: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `ping`, `ping6`, VLAN helpers, and forwarding harness state.

## Integration points
It ensures the alternate VXLAN UDP port is used by both device creation and `tc` encapsulation checks in the IPv6-underlay VLAN-aware topology.

## Risks
Coverage is limited to ping paths and does not test flood, unicast, PVID, or learning with port 8472. Relative sourcing can fail outside the expected selftest execution directory.

## Test/build signals
Expected signals are successful `ping_ipv4` and `ping_ipv6` results plus a final pass status from the base script with `VXPORT` shown as 8472.
