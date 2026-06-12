# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge.sh

## Purpose
This selftest validates routing through a VLAN-aware bridge used as a router-facing port. It checks that IPv4 and IPv6 forwarding works with the bridge self PVID present, fails when the PVID is removed, and recovers after the PVID is added or recreated through a late default-PVID configuration.

## Important APIs/Data Structures
The script uses `ALL_TESTS` as the ordered scenario list and `NUM_NETIFS=4` for host and router-facing interfaces. Its main functions are `h1_create`, `h2_create`, `router_create`, `config_remaster`, `config_remove_pvid`, `config_add_pvid`, `config_late_pvid`, and ping pass/fail helpers. The key kernel objects are VRFs, `br1` with `vlan_filtering 1`, bridge self VLAN 1, and addresses on hosts plus the bridge router interface.

## Control Flow
`setup_prepare` maps the four interfaces, prepares VRFs, creates both hosts, then builds the bridge router. The test sequence starts with successful pings, remasters the lower router port back through bridge membership, confirms connectivity, removes the bridge self PVID and expects pings to fail, then restores connectivity by adding the PVID and by toggling bridge `vlan_default_pvid` from 0 to 1.

## Dependencies
It sources `lib.sh` for VRF, interface, bridge, ping, status, cleanup, and `tests_run` helpers. Runtime dependencies include `ip`, `bridge`, IPv4/IPv6 ping tooling, and a forwarding selftest topology with four network interfaces.

## Integration Points
The test exercises the Linux bridge VLAN self-entry path as a router L3 endpoint. It integrates bridge VLAN state with normal routed host VRFs, making it relevant to bridge VLAN filtering, PVID handling, and router-on-bridge upper device behavior.

## Risks
The expected failure checks rely on neighbor and route state not masking a removed PVID. Bridge default PVID behavior is global to the bridge and could affect later checks if cleanup is skipped. Hardware or offload implementations that model bridge self VLANs differently may expose timing-sensitive failures.

## Test/Build Signals
Signals are `log_test` outcomes from `ping_test`, `ping6_test`, `ping_test_fails`, and `ping6_test_fails`, with final status reported through `EXIT_STATUS`. There is no build artifact; the file is an executable kselftest shell script.
