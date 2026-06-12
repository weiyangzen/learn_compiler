# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.h

## Purpose
Defines the common tunnel offload abstraction used by mlx5e TC. It gives protocol-specific tunnel modules a uniform operation table for capability checks, encapsulation header sizing and generation, decap parsing, encap-key equality, and optional remote-ifindex lookup.

## Important APIs/Data Structures
The tunnel type enum covers unknown, VXLAN, GENEVE, GRETAP, and MPLS-over-UDP. `struct mlx5e_encap_key` pairs an `ip_tunnel_key` with a tunnel operation table. `struct mlx5e_tc_tunnel` contains the protocol type, match level, and callbacks for `can_offload`, `calc_hlen`, `init_encap_attr`, `generate_ip_tun_hdr`, `parse_udp_ports`, `parse_tunnel`, `encap_info_equal`, and `get_remote_ifindex`.

The header exports global operation tables `vxlan_tunnel`, `geneve_tunnel`, `gre_tunnel`, and `mplsoudp_tunnel`, plus common helper declarations for route lookup, header creation/update, parsing, UDP port parsing, and encap-key equality.

## Control Flow
Common code first maps a netdevice to one of the exported tunnel operation tables. Encapsulation setup calls the tunnel’s init, sizing, and header-generation callbacks. Decapsulation parsing calls optional UDP-port and protocol-specific parsers before common outer IP parsing. Encapsulation cache lookup uses the tunnel-specific or generic equality helper.

## Dependencies
The declarations require `CONFIG_MLX5_ESWITCH`, mlx5 flow-steering types, TC classifier types, netdevice types, and mlx5e representor/private definitions. IPv6 header operations are available only when both inet and IPv6 support are compiled in; otherwise inline helpers return `-EOPNOTSUPP`.

## Integration Points
Implemented by `tc_tun.c` and protocol files `tc_tun_vxlan.c`, `tc_tun_geneve.c`, `tc_tun_gre.c`, and `tc_tun_mplsoudp.c`. Consumed by encapsulation management in `tc_tun_encap.c` and TC parser/offload paths.

## Risks
The operation table is a protocol contract; missing callbacks must be handled by common code. Equality must include protocol-specific options or encap entries can be incorrectly shared. The compile-time `CONFIG_MLX5_ESWITCH` boundary means callers must not assume these APIs exist outside eswitch builds.

## Test/Build Signals
Build coverage should include eswitch enabled/disabled and IPv6 enabled/disabled. Runtime tests should confirm each tunnel type maps to the expected operation table and that unsupported netdevices fail cleanly.
