# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1d.sh

## Purpose
Verifies routing over a VLAN-unaware 802.1D bridge when RIF creation and {port, VID}->FID mapping are applied in different orders.

## Important APIs and Data Structures
Creates H1/H2/H3 VLAN 10 topology, bridge `br0`, routed `swp3.10`, and helpers `bridge_rif_add`, `port_vid_map_rif`, `rif_port_vid_map`. Devlink `rifs` occupancy checks confirm bridge RIF allocation.

## Control Flow
Setup builds host VLANs, bridge, switch VLAN uppers, neighbor entries, and forwarding. Tests either add `swp1.10` to the bridge before RIF creation or after, then ping H1 to H3 and require hardware egress hits on `swp3`.

## Dependencies
Uses forwarding `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, VLAN helpers, tc flower, and devlink resource occupancy.

## Integration Points
Covers mlxsw ingress RIF configuration for 802.1D bridge FIDs and ensures existing/new port mappings route through the correct RIF.

## Risks
Unexpected IPv6 link-local RIFs are avoided via bridge addrgen sysctl. One software-forwarded neighbor packet is avoided by replacing neighbor state. Cleanup must unwind VLAN uppers and RIF address state in the right order.

## Test/Build Signals
Passes when RIF occupancy increments once and at least ten packets match the hardware egress filter in both creation orders. Requires six interfaces.
