# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_vlan_unaware.sh

## Purpose
This selftest validates basic bridge forwarding when VLAN filtering is disabled. It also checks that manipulating bridge VLAN/PVID metadata does not affect VLAN-unaware forwarding behavior.

## Important APIs and Data Structures
The topology has two host/switch pairs on `br0` with `mcast_snooping 0` and a low ageing time. Tests are `ping_ipv4`, `ping_ipv6`, `learning`, `flooding`, and `pvid_change`. Key APIs are `ip link add type bridge`, `bridge vlan add|del`, and library helpers `ping_test`, `ping6_test`, `learning_test`, and `flood_test`.

## Control Flow
`setup_prepare` initializes host addresses, creates the bridge without `vlan_filtering`, and enslaves two switch ports. Basic ping, learning, and flooding tests confirm standard L2 behavior. `pvid_change` adds VID 3 as PVID/untagged on `swp1`, reruns IPv4 and IPv6 reachability, deletes VID 3, and reruns the same checks to confirm VLAN-aware metadata has no effect while the bridge remains VLAN-unaware.

## Dependencies
It sources `lib.sh` and depends on standard bridge, VRF, ping, FDB learning, and flooding helpers.

## Integration Points
The script isolates VLAN-unaware behavior from the VLAN-aware test and verifies that shared bridge VLAN commands do not accidentally change datapath semantics when filtering is off.

## Risks
The test assumes bridge VLAN commands are accepted even when filtering is disabled. Learning/flooding checks can be affected by stale FDB entries or insufficient ageing wait time in the broader test environment.

## Test/Build Signals
Passing means a VLAN-unaware bridge continues to forward, learn, and flood normally despite PVID add/delete operations.
