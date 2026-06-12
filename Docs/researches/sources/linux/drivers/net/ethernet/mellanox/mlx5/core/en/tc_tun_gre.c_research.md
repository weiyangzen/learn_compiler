# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_gre.c

## Purpose
Provides GRE/GRETAP tunnel offload operations for mlx5e TC. It validates hardware support, builds GRE encapsulation headers, parses GRE decap matches, and exposes the `gre_tunnel` operation table.

## Important APIs/Data Structures
The exported `gre_tunnel` table has type `MLX5E_TC_TUNNEL_TYPE_GRETAP`, match level `MLX5_MATCH_L3`, no UDP parser, and generic encap equality. Internal helpers check `nvgre_encap_decap`, calculate GRE header length from tunnel flags, initialize reformat type `MLX5_REFORMAT_TYPE_L2_TO_NVGRE`, generate GRE headers, and parse GRE protocol/key matches.

## Control Flow
Encap header generation sets IP protocol to GRE, rejects checksum and sequence-number tunnel flags because hardware does not calculate them, emits TEB protocol, maps tunnel flags to GRE flags, and writes a GRE key when present. Decap parsing matches outer IP protocol GRE, GRE protocol TEB, and optional enc key ID as `gre_key.key`, then enables misc-parameter matching.

## Dependencies
Uses Linux GRE helpers and the common TC tunnel abstraction. Hardware support is gated by the eswitch `nvgre_encap_decap` capability.

## Integration Points
Selected for gretap and ip6gretap netdevices by common tunnel code. Used by header creation/update in `tc_tun.c`, decap parsing in `mlx5e_tc_tun_parse`, and encap sharing in `tc_tun_encap.c`.

## Risks
GRE checksum and sequence flags are unsupported for encapsulation. Decap matching is limited to TEB GRE protocol and optional key. Capability absence makes the tunnel unavailable for offload.

## Test/Build Signals
Test GRETAP encap/decap with and without keys, reject checksum/sequence options, verify IPv4 and IPv6 outer tunnel devices, and confirm fallback on firmware without NVGRE encap/decap.
