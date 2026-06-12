# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper_pvid.sh

## Purpose
This selftest validates PVID changes for bridge self VLANs when a VLAN upper is used for routing. It checks that setting, unsetting, and moving the PVID on bridge VLAN entries preserves expected IPv4 and IPv6 connectivity.

## Important APIs/Data Structures
`ALL_TESTS` covers baseline pings, `pvid_set_unset`, repeat pings, `pvid_set_move`, and final pings. The core objects are `br1` with VLAN filtering and default PVID 0, bridge self VLANs 10 and 20, a port VLAN for the router lower, and host/router VRFs.

## Control Flow
Setup creates the host/router topology and bridge VLAN 10 membership. `pvid_set_unset` adds VLAN 10 as PVID and then returns it to a non-PVID self entry. `pvid_set_move` marks VLAN 10 PVID and then moves the PVID to VLAN 20. Connectivity tests run around those transitions.

## Dependencies
It sources `lib.sh` and requires `ip`, `bridge`, VLAN-aware bridge support, VRF operations, forwarding helpers, and ping utilities.

## Integration Points
The script targets bridge self PVID state transitions as consumed by routed bridge/VLAN upper devices. It is relevant to bridge VLAN state machines and switchdev propagation of PVID moves.

## Risks
Changing the PVID between VLANs can leave stale PVID state in offload or software tables. The test relies on pings remaining valid despite transient VLAN state changes. If VLAN 20 lacks complete surrounding membership in an implementation, the move operation may reveal behavior differences.

## Test/Build Signals
Signals are successful IPv4 and IPv6 pings after each PVID mutation. Runtime exit status is the only test result; there is no compiled component.
