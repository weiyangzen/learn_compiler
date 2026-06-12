# Research: sources/linux/tools/testing/selftests/net/forwarding/q_in_vni.sh

## Purpose
Builds an IPv4 VXLAN/Q-in-VNI topology to test VLAN-tagged tenant traffic carried over VXLAN between network namespaces and physical test links.

## Important APIs/Data Structures
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `rp1_set_addr`, `rp1_unset_addr`, `switch_create`, `switch_destroy`, `vrp2_create`, `vrp2_destroy`, `ns_init_common`, `ns1_create`, `ns1_destroy`, `ns2_create`, `ns2_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`

## Control Flow
Setup creates VLANs on H1/H2, switch bridge/VXLAN state, router-port addressing, and two namespaces with veth endpoints. `test_all` runs IPv4 ping between tenant VLAN endpoints through the VXLAN/VNI mapping, then cleanup removes namespaces, VXLAN, bridge, VLANs, and host state.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`

## Integration Points
This is a standalone forwarding selftest using `lib.sh` for interface setup, namespace execution, ping helpers, and cleanup conventions.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success is IPv4 ping connectivity across the Q-in-VNI overlay and clean teardown of namespaces and devices.
