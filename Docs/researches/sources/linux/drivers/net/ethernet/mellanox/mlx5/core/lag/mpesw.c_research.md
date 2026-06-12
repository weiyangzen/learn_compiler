# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.c

## Purpose
Implements multiport eswitch (MPESW) LAG mode. It enables a LAG configuration where eswitch offloads and shared FDB support can aggregate multiple physical functions, assigns per-PF metadata to uplink ingress ACLs, blocks unsupported mirred forwarding to a bond, and updates aggregated vport speeds on port changes.

## Important APIs/Data Structures
Public functions are `mlx5_lag_mpesw_enable()`, `mlx5_lag_mpesw_disable()`, `mlx5_lag_mpesw_do_mirred()`, `mlx5_lag_is_mpesw()`, `mlx5_mpesw_speed_update_work()`, `mlx5_lag_mpesw_port_change_event()`, and `mlx5_lag_disable_mpesw()`. `ldev->lag_mpesw.pf_metadata[]` stores eswitch match metadata allocated for each port. `struct mlx5_mpesw_work_st` wraps synchronous enable/disable work queued on the LAG workqueue.

## Control Flow
Enable requests allocate a work item, queue it to `ldev->wq`, and wait for completion. The worker locks devcom and the LAG mutex, rejects concurrent mode changes, then runs `mlx5_lag_enable_mpesw()`. Enable checks mode, port-selection and firmware capabilities, eswitch offloads mode, basic LAG prerequisites, and shared FDB support. It allocates metadata, removes auxiliary devices, activates LAG in MPESW mode, rescans drivers, reloads IB reps, and updates aggregate speeds. Error paths undo driver flags, deactivate LAG, re-add devices, reload reps, and free metadata.

## Dependencies
Depends on eswitch offloads, eswitch ACL metadata helpers, LAG core mode transitions, devcom locking, mlx5 event notifiers, workqueues/completions, netdevice bond detection, and port change EQE definitions.

## Integration Points
Called by LAG control paths to enter/leave MPESW. It signals `MLX5_DEV_EVENT_MULTIPORT_ESW` when metadata changes, reloads IB representors through eswitch helpers, and exports `mlx5_lag_is_mpesw()` for other mlx5 modules. TC mirred handling calls `mlx5_lag_mpesw_do_mirred()` to reject forwarding to the bond in MPESW mode.

## Risks
Mode changes cross several subsystems: metadata allocation, driver rescans, IB representor reloads, and LAG activation must unwind in the right order. The synchronous queued-work pattern can return `-EAGAIN` during mode changes. Metadata cleanup must notify consumers before freeing match metadata. Speed update work can requeue itself while mode changes are in progress.

## Test/Build Signals
Requires `CONFIG_MLX5_ESWITCH` and firmware capabilities for port selection, create-LAG-when-not-master-up, and shared FDB. Runtime checks should cover enable/disable, failure injection through metadata or representor reload failures, port up/down speed refresh, and TC mirred-to-bond rejection message: `can't forward to bond in mpesw mode`.
