# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_vxlan.sh

## Purpose
Tests routing after VXLAN decapsulation when VNI-to-FID mapping and VLAN RIF creation occur in different orders.

## Important APIs and Data Structures
Creates bridge `br1`, VXLAN `vx4001` with VNI 104001, VRF `vrf-green`, SVI `vlan10`, optional SVI `vlan4001`, and payload builder `payload_get`. Tests are `vni_fid_map_rif` and `rif_vni_fid_map`.

## Control Flow
Setup creates the local VTEP loopback address, bridge VLANs 10/4001, a VXLAN device, and an underlay route from VRF2. Each test sends crafted VXLAN traffic from `rp2`, decapsulates to FID 4001, routes toward H1, and checks hardware egress packets on `swp1`.

## Dependencies
Uses `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, `ip link type vxlan`, `bridge vlan`, `vrf_create`, mausezahn, and devlink RIF resource counters.

## Integration Points
Connects VXLAN VNI/FID programming to SVI RIF creation and routed overlay forwarding in mlxsw.

## Risks
Hand-crafted VXLAN payloads depend on MACs and VNI encoding. Reverse path filtering is disabled globally and must be restored. The test requires VXLAN offload support and exact neighbor prepopulation.

## Test/Build Signals
Passes when RIF occupancy increases and ten injected VXLAN packets are routed in hardware in both orderings. Requires four interfaces and VXLAN support.
