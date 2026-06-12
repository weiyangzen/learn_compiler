# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/debugfs.c

## Purpose
Provides mlx5 debugfs visibility for devices, command statistics, firmware page accounting, VHCA ID, and live QP/EQ/CQ resource fields.

## Important APIs/Data Structures
- `mlx5_register_debugfs()` / `mlx5_unregister_debugfs()` manage the global `mlx5` debugfs root.
- `mlx5_qp_debugfs_init()`, `mlx5_eq_debugfs_init()`, `mlx5_cq_debugfs_init()`, and page/command helpers create per-device subtrees.
- `struct mlx5_rsc_debug` and `struct mlx5_field_desc` back per-resource files; field arrays name exposed QP/EQ/CQ attributes.
- `mlx5_cmdif_debugfs_init()` stores per-opcode `struct mlx5_cmd_stats` in `dev->cmd.stats`.

## Control Flow
Init creates root directories and file operations. Resource add functions allocate a debug object, create one directory per resource number, and install read-only field files. Reads query hardware state via mlx5 command interfaces, format string or numeric values, and return through `simple_read_from_buffer()`. Cleanup removes recursive subtrees and frees xarray-backed command stats.

## Dependencies
Depends on debugfs, mlx5 command/query layouts, QP/CQ/EQ core structures, xarray, spinlocks, and `lib/eq.h`.

## Integration Points
Called by mlx5 device/resource lifecycle code when devices and QP/EQ/CQ objects are created or destroyed. Exported QP helpers are available to other mlx5 modules.

## Risks
Debugfs reads issue live hardware queries and may return zero on allocation/query failure, so diagnostics can be ambiguous. The `dbg_read()` back-pointer arithmetic depends on the flexible allocation layout. Missing cleanup would leave stale debugfs entries or leaked command stats.

## Test/Build Signals
Build signals are compile coverage with `CONFIG_DEBUG_FS` and mlx5 enabled. Runtime signals are correct creation/removal of `/sys/kernel/debug/mlx5/...`, readable QP/EQ/CQ fields, and command stats reset/average behavior.
