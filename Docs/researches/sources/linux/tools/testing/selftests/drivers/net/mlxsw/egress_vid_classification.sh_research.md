# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/egress_vid_classification.sh

## Purpose
Checks that VLAN classification after routing works regardless of whether a {port, VID}->FID mapping or the bridge RIF is created first.

## Important APIs and Data Structures
Important helpers create three hosts with VLANs 10 and 20, bridge `br0`, routed VLAN `swp3.20`, `bridge_rif_add/del`, and two tests: `port_vid_map_rif` and `rif_port_vid_map`. Devlink `rifs` occupancy validates RIF creation.

## Control Flow
Setup prepares VRFs, forwarding, host VLANs, bridge state, and tc clsact. Each test orders VLAN mapping and bridge address creation differently, installs an egress hardware flower filter on `swp1`, pings from H1 VLAN to H3 VLAN, and requires at least ten hardware-routed packets.

## Dependencies
Uses `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, `vlan_create`, `__addr_add_del`, `devlink_resource_occ_get`, `tc_check_at_least_x_packets`, and neighbor replacement helpers.

## Integration Points
Targets mlxsw RIF/FID/VLAN map programming in the routed bridge path and verifies egress VID selection after routing.

## Risks
Hardware counter checks can be affected by unresolved-neighbor software packets, so static neighbor replacement is required. The test is order-sensitive and depends on bridge IPv6 addrgen suppression to avoid unexpected RIFs.

## Test/Build Signals
Success means RIF occupancy increases by one and tc egress filter sees routed packets in hardware in both orderings. Requires six interfaces.
