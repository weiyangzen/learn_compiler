# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_vlan.sh

## Purpose
This selftest validates routing through VLAN uppers when a VLAN-aware bridge switches its bridge self PVID between VLAN 555 and VLAN 777. It also verifies that non-PVID bridge self VLAN manipulation is rejected in the scenario under test.

## Important APIs/Data Structures
`ALL_TESTS` runs baseline pings, a `vlan` validation, reconfiguration to VLAN 777, failure checks for VLAN 555, success checks for VLAN 777, and restoration to VLAN 555. The data structures are host VLAN devices such as `$h1.555`, bridge `br1`, bridge self VLANs 555/777, and routed IPv4/IPv6 subnets on each VLAN.

## Control Flow
Setup creates host VLAN uppers, configures a VLAN-filtering bridge with default PVID 0, and installs bridge self and port VLANs. `vlan` attempts to add and remove a non-PVID VLAN and expects errors. `config_777` and `config_555` swap the bridge self PVID to move reachability between VLAN-specific host paths.

## Dependencies
It sources `lib.sh` and uses `ip`, `bridge`, VLAN upper handling, VRF helpers, forwarding helpers, and IPv4/IPv6 ping helpers.

## Integration Points
The file targets bridge self VLAN membership as consumed by VLAN upper devices and router addresses. It checks that only the configured PVID path is usable for routing and that bridge VLAN configuration rules are enforced.

## Risks
The intended ping failures depend on VLAN isolation remaining strict after PVID changes. Hardware offload paths might delay VLAN self-entry updates. The test also assumes specific bridge command failures for non-PVID self VLAN operations.

## Test/Build Signals
Signals include expected success/failure ping results, plus `check_err` results for non-PVID add/delete operations in `vlan`. There is no compile step; execution status is kselftest shell status.
