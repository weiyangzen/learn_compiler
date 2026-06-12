# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.h

## Purpose
Declares traffic type classifier enums, parameter structures, and APIs for mlx5 TTC flow table creation and management.

## Important APIs/Data Structures
`enum mlx5_traffic_types` covers IPv4/IPv6 TCP/UDP, IPsec AH/ESP, generic IPv4/IPv6/any, and decrypted ESP outer/inner TCP/UDP variants. `enum mlx5_tunnel_types` covers GRE, IPIP, and IPv4/IPv6 tunnel combinations. `struct mlx5_ttc_rule` stores a rule handle and default destination. `struct ttc_params` carries namespace, table attributes, per-traffic-type destinations, ignore bitmaps, tunnel destinations, and IPsec RSS flag.

## Control Flow
The header provides declarations only, plus `mlx5_ttc_is_decrypted_esp_tt()` as an inline range check for decrypted ESP traffic types.

## Dependencies
Includes `linux/mlx5/fs.h` and references mlx5 flow table, flow destination, core device, and namespace types.

## Integration Points
Used by mlx5 receive steering, LAG port selection, and IPsec code to construct protocol classifier tables and alter destinations at runtime.

## Risks
Traffic type enum order is significant because arrays in `fs_ttc.c` index directly by these values and the decrypted ESP inline check assumes a contiguous range. Callers must initialize all destinations they do not mark ignored.

## Test/Build Signals
Compile users that allocate arrays sized by `MLX5_NUM_TT` and `MLX5_NUM_TUNNEL_TT`. Runtime validation belongs to `fs_ttc.c` creation paths and destination update APIs.
