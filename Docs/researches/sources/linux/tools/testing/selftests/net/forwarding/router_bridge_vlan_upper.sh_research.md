# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper.sh

## Purpose
This test validates routing through VLAN uppers on a VLAN-aware bridge that has multiple bridge self VLANs. It verifies that deleting and recreating the VLAN configuration preserves IPv4 and IPv6 connectivity through the intended VLAN upper path.

## Important APIs/Data Structures
The test list contains baseline pings, `respin_config`, and repeat pings. `router_create` builds `br1` with `vlan_filtering 1`, bridge self VLANs 555 and 777, and lower-port VLAN memberships. The important routines are host setup, router setup/teardown, `respin_config`, and the ping helpers.

## Control Flow
Setup initializes hosts and the bridge router, then the first pings prove the initial VLAN upper route. `respin_config` removes and re-adds VLAN membership on bridge self and lower ports. The same pings then prove that the recreated VLAN state still feeds the VLAN upper data path.

## Dependencies
It sources `lib.sh`, uses bridge VLAN operations, VLAN upper interfaces, VRF setup, forwarding enable/restore, and IPv4/IPv6 ping helpers.

## Integration Points
The file integrates bridge VLAN filtering with VLAN upper devices on the bridge, especially reconfiguration of bridge self VLANs. It complements PVID-specific tests by checking non-default VLAN upper connectivity after a configuration refresh.

## Risks
Stale offloaded VLAN entries can allow the second ping phase to pass or fail incorrectly. Deleting lower-port VLANs can briefly interrupt forwarding and interact with neighbor cache timing. Cleanup must remove VLAN memberships before bridge teardown.

## Test/Build Signals
Pass criteria are successful IPv4 and IPv6 pings before and after `respin_config`. The script has no build output and reports only kselftest runtime status.
