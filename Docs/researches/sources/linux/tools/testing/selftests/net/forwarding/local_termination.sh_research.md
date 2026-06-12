# Research: sources/linux/tools/testing/selftests/net/forwarding/local_termination.sh

## Purpose
Validates local packet termination across standalone devices, VLANs, VLAN-aware/unaware bridges, VLANs stacked over bridged ports or bridges, and multicast route preparation.

## Important APIs/Data Structures
- `ALL_TESTS`: `standalone`, `vlan_unaware_bridge`, `vlan_aware_bridge`, `test_vlan`, `\`, `vlan_over_vlan_unaware_bridged_port`, `vlan_over_vlan_aware_bridged_port`, `\`, `vlan_over_vlan_unaware_bridge`, `vlan_over_vlan_aware_bridge`
- functions: `send_raw`, `send_uc_ipv4`, `check_rcv`, `mc_route_prepare`, `mc_route_destroy`, `run_test`, `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `h1_vlan_create`, `h1_vlan_destroy`, `h2_vlan_create`, `h2_vlan_destroy`, `bridge_create`, `bridge_destroy`, `macvlan_create`, `macvlan_destroy`
- key helpers include `send_raw`, `send_uc_ipv4`, `check_rcv`, `mc_route_prepare`, `run_test`, topology helpers for VLAN/bridge/macvlan creation, and scenario functions named in `ALL_TESTS`

## Control Flow
The script creates H1/H2 links, optional VLANs, bridges, and macvlan receive endpoints; `run_test` sends raw, unicast IPv4, and multicast traffic across selected send/receive interface combinations and checks whether the local endpoint receives packets as expected. Scenario functions construct each topology variant and tear it down immediately after their checks.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`, `$MZ`, `tcpdump`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Pass/fail is driven by receive checks for expected local termination or non-termination for each topology case, then aggregated through `tests_run`.
