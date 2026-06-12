# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_vxlan.c

## Purpose
Provides VXLAN tunnel offload operations for mlx5e TC. It checks VXLAN hardware support and registered UDP ports, emits VXLAN encapsulation headers, parses VNI and GBP decap matches, and exposes remote-ifindex lookup for route selection.

## Important APIs/Data Structures
The exported `vxlan_tunnel` table has type `MLX5E_TC_TUNNEL_TYPE_VXLAN`, match level `MLX5_MATCH_L4`, option-aware equality, and a `get_remote_ifindex` callback. Internal helpers validate `vxlan_encap_decap`, calculate `VXLAN_HLEN`, check registered VXLAN UDP destination ports through `mlx5_vxlan_lookup_port`, initialize `MLX5_REFORMAT_TYPE_L2_TO_VXLAN`, generate headers, parse GBP options, and parse VNI matches.

## Control Flow
Encap initialization verifies that the tunnel UDP destination port is registered with hardware. Header generation writes UDP destination port, sets the VXLAN VNI flag and VNI field, and optionally emits a GBP header from VXLAN metadata when tunnel options are present.

Decap parsing first applies common UDP parsing and registered-port validation. If an enc key ID is present, it either maps VNI into the symbolic misc VXLAN VNI field or, when GBP options are also matched, maps GBP and VNI into custom tunnel header fields in `misc_parameters_5`.

## Dependencies
Uses Linux VXLAN and IP tunnel metadata helpers, mlx5 VXLAN port registry, TC tunnel common helpers, and firmware capability bits for VXLAN VNI and custom tunnel-header matching.

## Integration Points
Selected by `mlx5e_get_tc_tun` for VXLAN netdevices. Route lookup can use the VXLAN default destination remote ifindex. Encap cache equality compares generic tunnel key plus VXLAN option data.

## Risks
VXLAN UDP ports must be registered with mlx5 hardware or offload is rejected. VXLAN GBP option matching requires custom tunnel-header support and strict option type/length/mask validation. VNI matching without GBP requires the firmware symbolic VXLAN VNI field. Tunnel option length must match the expected VXLAN metadata size for encapsulation.

## Test/Build Signals
Test registered and unregistered VXLAN ports, encap with and without GBP, decap VNI match, decap GBP+VNI match, invalid GBP option type/length/mask, and route lookup using remote ifindex.
