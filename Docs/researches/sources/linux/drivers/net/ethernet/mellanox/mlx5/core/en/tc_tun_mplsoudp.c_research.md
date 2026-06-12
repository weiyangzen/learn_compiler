# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_mplsoudp.c

## Purpose
Implements MPLS-over-UDP tunnel operations for mlx5e TC, targeting bareudp-style MPLS encapsulation and decapsulation through the common tunnel abstraction.

## Important APIs/Data Structures
The exported `mplsoudp_tunnel` table has type `MLX5E_TC_TUNNEL_TYPE_MPLSOUDP`, match level `MLX5_MATCH_L4`, generic encap equality, and callbacks for capability, header length, encap initialization, UDP/MPLS header generation, UDP port parsing, and MPLS decap parsing.

The implementation uses `struct mlx5e_mpls_info` stored on the encap entry for label, TTL, TC, and bottom-of-stack values.

## Control Flow
Encap initialization sets `MLX5_REFORMAT_TYPE_L2_TO_L3_TUNNEL`. Header generation writes UDP destination port from the tunnel key and encodes the MPLS shim after the UDP header. Decap parsing first requires either the Ethernet MPLS-over-UDP stateless tunnel capability or the CW MPLS UDP flex parser. It rejects enc key ID matching, optionally parses a single MPLS LSE, and maps label, TC, BOS, and TTL into `misc_parameters_2`.

## Dependencies
Uses Linux bareudp and MPLS helpers, the common TC tunnel parser, and mlx5 capability bits for L3 tunnel reformat and MPLS-over-UDP parsing.

## Integration Points
Selected by `mlx5e_get_tc_tun` for bareudp netdevices. Common code calls its callbacks for encap header generation and decap matching. Parsed MPLS action metadata is supplied through `mlx5e_encap_entry`.

## Risks
Only the first MPLS label stack entry is supported for matching. Enc key ID is unsupported. Hardware capability requirements differ between encapsulation and parsing, so one direction may be unavailable. Incorrect MPLS metadata on the encap entry would produce a wrong shim header.

## Test/Build Signals
Test bareudp/MPLS encap, decap with no MPLS match, decap with one LSE, rejection of multiple LSE masks, rejection of enc key ID, and firmware without MPLS-over-UDP parser support.
