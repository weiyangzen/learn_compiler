# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_geneve.c

## Purpose
Provides the GENEVE implementation of the mlx5e TC tunnel operation table. It checks hardware support, sizes and emits GENEVE headers, validates UDP destination port, parses GENEVE decap matches including VNI and options, and defines option-aware encap-key equality.

## Important APIs/Data Structures
The exported object is `geneve_tunnel`, a `struct mlx5e_tc_tunnel` with type `MLX5E_TC_TUNNEL_TYPE_GENEVE` and match level `MLX5_MATCH_L4`. Internal helpers include `mlx5e_tc_tun_can_offload_geneve`, `mlx5e_tc_tun_calc_hlen_geneve`, `mlx5e_tc_tun_parse_udp_ports_geneve`, `mlx5e_tc_tun_init_encap_attr_geneve`, `mlx5e_gen_ip_tunnel_header_geneve`, and parsers for VNI, options, and fixed GENEVE parameters.

## Control Flow
Encap initialization sets the tunnel pointer and uses `MLX5_REFORMAT_TYPE_L2_TO_VXLAN` because firmware consumes a supplied L2-to-UDP tunnel header similarly to VXLAN. Header generation emits UDP destination port, GENEVE version, option length, OAM/critical bits, VNI from tunnel ID, TEB protocol, and optional TLVs.

Decap parsing first parses UDP ports and requires the default GENEVE UDP port. It then forces OAM off, optionally matches protocol type, parses VNI when requested and supported, validates option type/length/capabilities, creates a GENEVE TLV option object, and writes option data into misc3 match fields.

## Dependencies
Uses Linux GENEVE tunnel definitions, mlx5 `lib/geneve` TLV support, TC tunnel common helpers, flow dissectors for enc key ID and options, and firmware capability bits for GENEVE parser fields.

## Integration Points
The operation table is selected by `mlx5e_get_tc_tun` for GENEVE netdevices. Common tunnel code calls it for header size/generation and decap parsing. Encapsulation cache equality delegates to `mlx5e_tc_tun_encap_info_equal_options` with `IP_TUNNEL_GENEVE_OPT_BIT`.

## Risks
Only the default GENEVE UDP port is accepted. Option matching supports constrained TLV lengths and effectively one option data field. Matching zero option data is rejected. Hardware must advertise GENEVE flex parser and specific FDB match fields; otherwise offload fails. Endianness-sensitive VNI extraction is handled manually.

## Test/Build Signals
Test GENEVE encap with and without options, decap with default and nondefault ports, VNI match, OAM/protocol constraints, option length limits, unsupported option type, and firmware without GENEVE option fields. Build requires GENEVE and mlx5 geneve library definitions.
