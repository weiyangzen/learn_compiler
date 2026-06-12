# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1q.sh

## Purpose
Tests IPv4 VXLAN bridging over an 802.1q VLAN-aware bridge. It maps VLAN 10 and VLAN 20 to separate VXLAN devices, then verifies local and remote connectivity, flood isolation, static unicast forwarding, PVID behavior, and learning/ageing.

## Important APIs/data structures
Important functions include `h1_create`, `switch_create`, `ns_init_common`, `reapply_config`, `vxlan_flood_test`, `vxlan_fdb_add_del`, `test_unicast`, `test_pvid`, `__test_learning`, and `test_learning`. Data structures are VLAN subinterfaces, `br1` with `vlan_filtering 1`, `vx10`, `vx20`, namespace bridges, FDB entries with VLAN IDs, and per-device `tc` counters.

## Control flow
Setup creates VLAN hosts, a local bridge with two VXLAN ports, two remote namespaces, and records MACs. Tests run once, reapply bridge/VXLAN attachment order, then repeat selected tests through `ALL_TESTS`.

## Dependencies
The script sources `lib.sh` and uses `ip`, `bridge`, `tc`, `$MZ`, `vlan_create`, `simple_if_init`, `ping_test`, and counter helpers.

## Integration points
It validates VLAN-aware bridge integration with VXLAN FDB entries, per-VLAN PVID state, and bridge/VXLAN learning. `VXPORT` is externally overridable for wrapper coverage.

## Risks
Counter expectations are exact and can be disturbed by stray ICMP traffic. Learning tests rely on ageing timers and explicit sleeps. VLAN/PVID state must be restored correctly to avoid cascading failures.

## Test/build signals
Signals include successful VLAN pings, exact flood/unicast counter deltas per VLAN, correct behavior when PVID is removed/re-added, and FDB entries appearing, being deleted, and ageing out.
