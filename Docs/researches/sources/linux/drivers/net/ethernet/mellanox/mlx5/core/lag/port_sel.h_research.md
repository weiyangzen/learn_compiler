# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.h

## Purpose
Declares the LAG port-selection data structures and public create/modify/destroy interface used to build hardware flow steering for LAG hash bucket selection.

## Important APIs/Data Structures
`struct mlx5_lag_definer` groups a match definer, flow table, flow group, and the rule array sized by `MLX5_MAX_PORTS * MLX5_LAG_MAX_HASH_BUCKETS`. `struct mlx5_lag_ttc` stores a TTC table plus traffic-type-indexed definers. `struct mlx5_lag_port_sel` holds the traffic-type bitmap, tunnel flag, and outer/inner TTC groups. Public APIs are `mlx5_lag_port_sel_create()`, `mlx5_lag_port_sel_modify()`, and `mlx5_lag_port_sel_destroy()`.

## Control Flow
The header has compile-time control flow only. With `CONFIG_MLX5_ESWITCH`, the real functions in `port_sel.c` are declared. Without eswitch support, create and modify return success and destroy is a no-op.

## Dependencies
Includes `lib/fs_ttc.h`, which supplies traffic type enums, TTC table declarations, and flow destination parameter structures. It also depends on LAG sizing constants and mlx5 flow steering types available through included mlx5 headers in consumers.

## Integration Points
Embedded in `struct mlx5_lag` as the port-selection state used by LAG activation and rebalance code. TTC tables created here are consumed as flow destinations by broader mlx5 flow steering and port-selection namespaces.

## Risks
The fixed rule array size must match the maximum port and bucket counts used by LAG. The no-op stubs in non-eswitch builds can hide absent hardware steering at compile time. The data model separates outer and inner definers by traffic type, so callers must destroy only after both TTC layers are no longer referenced.

## Test/Build Signals
Compile coverage should include eswitch and non-eswitch builds. Runtime validation belongs to `port_sel.c`: create/destroy symmetry, per-bucket rule count, inner TTC creation when tunnel hashing is enabled, and destination modification across all selected traffic types.
