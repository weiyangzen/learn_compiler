# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_symmetric.sh

## Purpose
Tests IPv4 symmetric VXLAN routing with L2 VNIs for VLANs 10 and 20 plus an L3 VNI on VLAN 4001. It verifies local and remote host reachability across same-VLAN and inter-VLAN paths.

## Important APIs/data structures
Key functions are `hx_create`, `switch_create`, `spine_create`, `ns_switch_create`, `__l2_vni_init`, `l2_vni_init`, `__l3_vni_init`, `l3_vni_init`, and `ping_ipv4`. Devices include `vx10`, `vx20`, `vx4001`, `vlan10`, `vlan20`, `vlan4001`, `br1`, `vrf-green`, and `vrf-spine`.

## Control flow
`setup_prepare` builds local hosts and switch, creates a veth underlay to `ns1`, brings up the spine, initializes the remote namespace, then programs L2 FDB/neighbor state and L3 VNI routes on both VTEPs. `tests_run` executes only `ping_ipv4`.

## Dependencies
The script sources `lib.sh` and depends on `ip`, `bridge`, VRF helpers, `mac_get`, `in_ns`, `ping_test`, and forwarding harness cleanup.

## Integration points
It combines bridge VLAN filtering, anycast gateway MACs, L2 VNI external-learn entries, L3 VNI next-hop routes, and remote namespace VTEP emulation. This is the symmetric-routing complement to the asymmetric script.

## Risks
The L3 VNI route and neighbor programming must match MACs and VTEP IPs on both sides. Cleanup must remove VLAN 4001 and `vx4001` in the correct order to avoid leftover state.

## Test/build signals
Positive signal is successful IPv4 pings for local/local, local/remote same-VLAN, and local/remote inter-VLAN cases. Any failure propagates through `ping_test` and `$EXIT_STATUS`.
