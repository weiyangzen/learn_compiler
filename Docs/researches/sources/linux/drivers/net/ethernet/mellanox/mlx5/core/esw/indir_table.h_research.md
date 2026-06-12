# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/indir_table.h

## Purpose
`indir_table.h` declares the E-Switch indirect table API used by TC offload code and provides no-op/error stubs when classifier action offload support is disabled.

## Important APIs/Data Structures
- `mlx5_esw_indir_table_init()` and `_destroy()` manage the indirect table container.
- `mlx5_esw_indir_table_get()` and `_put()` manage per-vport indirect table references.
- `mlx5_esw_indir_table_needed()` decides whether a flow should use the table.
- `mlx5_esw_indir_table_decap_vport()` extracts the tunnel decap vport from a flow attribute.
- Forward declarations rely on `struct mlx5_esw_indir_table`, `struct mlx5_eswitch`, `struct mlx5_flow_attr`, and `struct mlx5_flow_table`.

## Control Flow
The header has inline stub control flow only when `CONFIG_MLX5_CLS_ACT` is disabled: init returns `NULL`, get returns `-EOPNOTSUPP`, needed returns false, and put/destroy do nothing.

## Dependencies
- Conditioned on `CONFIG_MLX5_CLS_ACT`.
- Full implementations are in `indir_table.c`.

## Integration Points
- TC offload and E-Switch offloads code can include this header unconditionally and rely on stubs for unsupported builds.
- The API bridges flow attributes and FDB flow table selection.

## Risks
- Disabled-build `init()` returns `NULL` rather than an error pointer, so callers must treat the table pointer as optional.
- The API uses a `decap` boolean in get/put; mismatched values leak or prematurely release recirculation resources.

## Test/Build Signals
- Compile both `CONFIG_MLX5_CLS_ACT=y` and disabled builds to verify implementation/stub users.
- Runtime test should confirm unsupported builds do not attempt indirect table offload.
