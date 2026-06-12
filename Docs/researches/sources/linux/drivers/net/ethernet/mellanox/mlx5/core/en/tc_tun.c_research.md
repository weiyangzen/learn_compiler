# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.c

## Purpose
Implements common tunnel TC offload support for mlx5e. It identifies supported tunnel devices, performs IPv4/IPv6 route and neighbor lookup, builds encapsulation Ethernet/IP headers, updates cached headers, parses decapsulation matches, and resolves route information for RX tunnel flows.

## Important APIs/Data Structures
`struct mlx5e_tc_tun_route_attr` carries temporary route lookup state: output device, route device, flow key, neighbor, and TTL. Public APIs include `mlx5e_get_tc_tun`, IPv4/IPv6 create/update header helpers, `mlx5e_tc_tun_route_lookup`, `mlx5e_tc_tun_device_to_offload`, `mlx5e_tc_tun_init_encap_attr`, `mlx5e_tc_tun_parse`, and `mlx5e_tc_tun_parse_udp_ports`.

The implementation dispatches through `struct mlx5e_tc_tunnel` operations declared in `tc_tun.h`, with concrete implementations for VXLAN, GENEVE, GRE, and MPLS-over-UDP.

## Control Flow
For encapsulation, the caller initializes tunnel-specific attributes, then the IPv4 or IPv6 header creation path fills flowi fields from `ip_tunnel_key`, performs route lookup, verifies output device eligibility, resolves a neighbor, checks the hardware maximum encapsulation size, allocates a header buffer, attaches the encap entry to representor neighbor tracking, copies the destination MAC, emits Ethernet and IP headers, invokes the tunnel-specific header generator, and creates a packet reformat object when the neighbor is valid.

Header update follows the same route/neighbor/header-generation pattern but replaces the existing cached header and updates neighbor device state. Decapsulation parsing validates the tunnel type, lets tunnel-specific parsers add UDP/protocol/VNI/options matches, parses outer encapsulated IP addresses and IP fields, rejects unsupported TTL matching, and forces fragment-free outer packets.

`mlx5e_tc_tun_route_lookup` resolves reverse routes for decap flows, handling VF tunnel vports and OVS internal ports when supported.

## Dependencies
Uses Linux route, neighbor, VLAN, VXLAN, GRE, GENEVE, bareudp, DSCP, and IPv6 APIs. mlx5 dependencies include eswitch representors, LAG/multipath helpers, packet reformat allocation, TC match helpers, internal-port helpers, and representor neighbor tracking.

## Integration Points
`tc_tun_encap.c` calls header create/update and route lookup while attaching encapsulation or decapsulation resources. Protocol-specific tunnel files provide the per-tunnel operation tables. TC parser code uses `mlx5e_tc_tun_parse` for flower decap rules. Representor neighbor code uses attached encap entries to validate or invalidate offloaded flows.

## Risks
Route-device and output-device selection is constrained by eswitch parent IDs, uplink representors, VLANs, OVS masters, LAG SR-IOV, and MPESW state; unsupported topologies return `-EOPNOTSUPP`. Neighbor validity controls whether a hardware reformat object can be used, so flows may be punted until neighbor update. Encapsulation size must stay within firmware capability. IPv6 support is compiled out unless both `CONFIG_INET` and `CONFIG_IPV6` are enabled.

## Test/Build Signals
Build with IPv4-only and IPv4+IPv6 configurations. Runtime tests should cover VXLAN/GENEVE/GRE/MPLS encap and decap, VLAN route devices, unresolved-to-resolved neighbor transitions, LAG/multipath routes, OVS internal ports, TTL match rejection on unsupported firmware, and hardware max-encap-size errors.
