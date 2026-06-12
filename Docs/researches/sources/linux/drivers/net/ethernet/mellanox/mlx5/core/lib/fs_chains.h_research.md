# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.h

## Purpose
Declares the mlx5 flow-table chains API and attributes used by TC/offload code to request chain, priority, and level tables.

## Important APIs/Data Structures
`enum mlx5_chains_flags` advertises chain/prio support, ignore-flow-level support, and tunnel flow table support. `struct mlx5_chains_attr` supplies namespace, base priority/level, flags, group count, default flow table, and mapping context. Public APIs cover support queries, range queries, get/put table, TC end table, global table create/destroy, chain mapping, create/destroy, end table update, and debug info.

## Control Flow
When `CONFIG_MLX5_CLS_ACT` is enabled, functions are implemented by `fs_chains.c`. Without it, key APIs return unsupported or no-op defaults: ignore-flow-level false, get/end table errors, create NULL, and destroy/print no-op.

## Dependencies
Includes `linux/mlx5/fs.h` and references `struct mlx5_core_dev`, `struct mlx5_flow_table`, `struct mapping_ctx`, and `struct mlx5_mapped_obj`.

## Integration Points
Included by mlx5 TC, eswitch, and NIC flow steering code that needs chain semantics. Mapping APIs integrate with metadata restore logic for datapath-to-software chain recovery.

## Risks
Callers must pair `mlx5_chains_get_table()` and `mlx5_chains_put_table()` for exact chain/prio/level tuples. Non-CLS_ACT stubs can compile unsupported paths that only fail at runtime. Attribute values such as default flow table and mapping context must outlive the chains object.

## Test/Build Signals
Compile with and without `CONFIG_MLX5_CLS_ACT`. Runtime tests should verify support queries match device capabilities and that users handle `-EOPNOTSUPP` or NULL returns from fallback paths.
