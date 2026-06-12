# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_symmetric_ipv6.sh

## Purpose
Tests IPv6 symmetric VXLAN routing with L2 VNIs and an L3 VNI. It validates IPv6 host reachability across local and remote VLANs using IPv6 VTEP addresses and `/128` L3 VNI routes.

## Important APIs/data structures
Important functions are `hx_create`, `switch_create`, `spine_create`, `ns_switch_create`, `__l2_vni_init`, `l2_vni_init`, `__l3_vni_init`, `l3_vni_init`, and `ping_ipv6`. The topology uses `vx10`, `vx20`, `vx4001`, VLAN interfaces, `vrf-green`, `vrf-spine`, IPv6 neighbors, and external-learn bridge FDB entries.

## Control flow
Setup creates hosts, the local switch, IPv6 spine, remote namespace, and L2/L3 VNI state on both VTEPs. It enables forwarding in `ns1`, then `tests_run` executes `ping_ipv6`.

## Dependencies
The script sources `lib.sh` and uses `ip`, `bridge`, VRF helpers, `in_ns`, `mac_get`, `ping6_test`, and IPv6 VXLAN zero-checksum options.

## Integration points
It exercises IPv6 VXLAN underlay and overlay routing, L3 VNI route installation, and bridge VLAN filtering with an anycast gateway MAC. It is the symmetric IPv6 counterpart to `vxlan_asymmetric_ipv6.sh`.

## Risks
The local switch has a duplicate `ip address add 2001:db8:1::2/64 dev vlan10` line, which could be a setup fragility if the command is not idempotent in the current environment. IPv6 route selection and DAD timing can also affect setup.

## Test/build signals
Success is visible through five `ping6_test` path checks and final `$EXIT_STATUS`. Failures indicate L2 VNI, L3 VNI, or IPv6 underlay route programming problems.
