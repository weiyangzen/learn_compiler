# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.h

## Purpose
`lag.h` defines mlx5 LAG private types, flags, modes, iteration helpers, capability checks, and cross-file APIs used by LAG core, debugfs, multipath, MPESW, e-switch, and other mlx5 subsystems.

## Important APIs/Data Structures
Constants include `MLX5_LAG_MAX_HASH_BUCKETS` and `MLX5_LAG_XA_MARK_MASTER`. Enums define PF indices, readiness flag, mode flags, and `enum mlx5_lag_mode` (`NONE`, `ROCE`, `SRIOV`, `MULTIPATH`, `MPESW`).

`struct lag_func` represents one PF with core device, netdevice, drop-rule state, xarray index, and port-change notifier. `struct lag_tracker` mirrors Linux bond state: TX type, per-port lower state, bonded/inactive flags, hash type, and bond speed. `struct mlx5_lag` holds mode, flags, port/bucket counts, mapping, refcount, PF xarray, tracker, workqueue/work items, netdev notifier, namespace, multipath/port-selection/MPESW state, lock, and demux flow-steering state.

Inline helpers include `mlx5_lag_dev()`, `mlx5_lag_pf()`, `mlx5_lag_xa_to_dev_idx()`, `mlx5_lag_pf_by_dev_idx()`, `__mlx5_lag_is_active()`, `mlx5_lag_is_ready()`, and `mlx5_lag_is_supported()`. Iteration macros wrap sparse xarray traversal.

## Control Flow
The header establishes how callers traverse registered PFs and how mode state is queried. LAG code uses the public declarations to add/remove devices, activate/deactivate/modify LAG, initialize demux tables, add/delete demux rules, update vport aggregate speed, disable/enable mode changes, and query registered device ordering.

## Dependencies
The header includes debugfs, xarray, mlx5 flow steering, `mlx5_core.h`, and local LAG-adjacent headers `mp.h`, `port_sel.h`, and `mpesw.h`.

## Integration Points
`lag.c` implements most declarations, `debugfs.c` consumes state and helpers, and e-switch/flow-steering/users of LAG query helpers include this header to coordinate with active LAG state.

## Risks
The iteration macros depend on `mlx5_get_next_ldev_func()` and `mlx5_get_pre_ldev_func()` returning sentinel values correctly for sparse xarray entries. `mlx5_lag_is_supported()` bakes in firmware constraints for vport group manager, lag master, port count, and device index. Consumers must respect locking expectations because many helpers return raw pointers into `ldev`.

## Test/Build Signals
Build signals include field/prototype drift across LAG core, debugfs, MP, MPESW, and e-switch code. Runtime signals include correct PF ordering, master marking, and capability rejection for unsupported devices or port counts.
