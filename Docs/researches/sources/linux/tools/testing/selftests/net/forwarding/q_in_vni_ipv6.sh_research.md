# Research: sources/linux/tools/testing/selftests/net/forwarding/q_in_vni_ipv6.sh

## Purpose
Builds the IPv6 variant of the VXLAN/Q-in-VNI topology, testing VLAN-tagged tenant traffic carried over VXLAN with IPv6 addressing.

## Important APIs/Data Structures
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `rp1_set_addr`, `rp1_unset_addr`, `switch_create`, `switch_destroy`, `vrp2_create`, `vrp2_destroy`, `ns_init_common`, `ns1_create`, `ns1_destroy`, `ns2_create`, `ns2_destroy`, `setup_prepare`, `cleanup`, `ping_ipv6`

## Control Flow
Setup mirrors `q_in_vni.sh` with IPv6 addresses, VLANs, bridge/VXLAN devices, router-port state, and two namespaces. `test_all` runs IPv6 ping across the tenant overlay and cleanup removes the complete namespace and device graph.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `ping_`

## Integration Points
This standalone scenario relies on `lib.sh` for namespace, interface, VLAN, bridge, and ping orchestration.

## Risks
Primary risks are stale topology assumptions, missing kernel/iproute2 feature support, timing-sensitive packet counters, and incomplete cleanup leaving VRFs, VLANs, tunnels, qdiscs, or namespaces behind for later tests.

## Test/Build Signals
Success is IPv6 ping connectivity across the Q-in-VNI overlay with no cleanup failures.
