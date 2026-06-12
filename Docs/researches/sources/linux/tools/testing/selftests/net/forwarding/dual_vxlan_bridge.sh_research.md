# Research: sources/linux/tools/testing/selftests/net/forwarding/dual_vxlan_bridge.sh

## Purpose
This selftest validates two simultaneous VXLAN bridge services: one VLAN-aware 802.1ad bridge carrying VLAN 100 over VNI 1000 and one VLAN-unaware bridge carrying VLAN 20 over VNI 2000. It verifies local-to-remote reachability through both VXLAN overlays.

## Important APIs and Data Structures
The script uses `VXPORT` defaulting to 4789, `ALL_TESTS` defaulting to `ping_ipv4`, and six netifs plus two veth pairs and two network namespaces. Important helpers are `switch_create`, `vrp2_create`, `ns_init_common`, `ns1_create`, and `ns2_create`. It uses `ip link add type vxlan`, bridge FDB flood entries, VLAN subinterfaces, veth peers, VRFs, and namespace execution through `in_ns`.

## Control Flow
Setup creates local host VLANs, two local bridges, local VXLAN devices, an underlay router interface, veth links to `ns1` and `ns2`, and remote bridge/VXLAN endpoints inside namespaces. The local switch installs static VXLAN flood destinations to the remote endpoints; each namespace installs reciprocal flood destinations and routes back to the local underlay. `ping_ipv4` checks `h1` to remote VLAN 10 service and `h2` to remote VLAN 20 service.

## Dependencies
It sources `lib.sh` and requires VXLAN, bridge VLAN filtering, 802.1ad VLAN protocol, network namespaces, veth, VRFs, and forwarding.

## Integration Points
The file exercises bridge, VXLAN, static FDB, namespace, and VRF interactions in a mixed VLAN-aware/VLAN-unaware overlay scenario.

## Risks
Cleanup crosses namespaces and veth ownership, so partial setup failures can leave stale devices. Hardware offload may split behavior between local switch and software namespaces.

## Test/Build Signals
Passing pings show both VXLAN bridge domains forward through their intended VLAN and namespace topology.
