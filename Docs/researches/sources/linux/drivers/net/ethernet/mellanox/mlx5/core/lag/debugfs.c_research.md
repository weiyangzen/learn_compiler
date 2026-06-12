# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/debugfs.c

## Purpose
`lag/debugfs.c` exposes read-only debugfs views of mlx5 LAG state, including active mode type, port selection mode, active/disabled state, flags, port mapping, and member devices.

## Important APIs/Data Structures
The file operates on `struct mlx5_lag`, `struct lag_tracker`, and `struct lag_func` from `lag.h`. It defines `seq_file` show functions for `type`, `port_sel_mode`, `state`, `flags`, `mapping`, and `members`, then creates files using `DEFINE_SHOW_ATTRIBUTE`.

Public functions are `mlx5_ldev_add_debugfs()` and `mlx5_ldev_remove_debugfs()`.

## Control Flow
`mlx5_ldev_add_debugfs()` creates a `lag` directory under the mlx5 device debugfs root and creates read-only files. Each show function retrieves `mlx5_lag_dev(dev)`, locks `ldev->lock`, snapshots active state or mapping data, unlocks, and prints results. Inactive-only files generally return `-EINVAL` when LAG is disabled, while `state` reports `active` or `disabled`.

`mapping_show()` prints active ports for hash-based mode using `mlx5_infer_tx_enabled()` or virtual-to-physical map entries for affinity/native mapping. `members_show()` lists device names for registered PFs.

## Dependencies
The file depends on debugfs, seq_file helpers, and LAG helpers declared in `lag.h`, especially `mlx5_get_str_port_sel_mode()`, `mlx5_infer_tx_enabled()`, and `mlx5_ldev_for_each()`.

## Integration Points
`mlx5_lag_add_mdev()` calls `mlx5_ldev_add_debugfs()` after a LAG-capable device joins the shared LAG object. `mlx5_lag_remove_mdev()` removes the debugfs tree early during device removal.

## Risks
Debug output is a live snapshot and depends on correct `ldev->lock` usage. Files that return `-EINVAL` when inactive may look like read errors to scripts. Mapping output differs by hash versus affinity mode, so consumers must parse based on `port_sel_mode`.

## Test/Build Signals
Runtime validation is reading `/sys/kernel/debug/.../lag/{type,port_sel_mode,state,flags,mapping,members}` during inactive and active LAG modes. Build signals include missing debugfs/seq_file symbols or drift in LAG structure fields.
