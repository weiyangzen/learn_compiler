# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/dev.c

## Purpose
Owns mlx5 auxiliary-device discovery and attachment for Ethernet, representor, RDMA, vDPA/vnet, DPLL, multiport, and fwctl child drivers.

## Important APIs/Data Structures
- `mlx5_adev_devices[]` maps protocol slots to auxiliary suffixes plus support/enabled predicates.
- `mlx5_attach_device()`, `mlx5_detach_device()`, `mlx5_register_device()`, `mlx5_unregister_device()`, and `mlx5_rescan_drivers_locked()` drive child device lifecycle.
- Capability helpers include `mlx5_eth_supported()`, `mlx5_vnet_supported()`, and `mlx5_rdma_supported()`.
- `mlx5_adev_idx_alloc()` / `mlx5_adev_idx_free()` allocate auxiliary IDs with an IDA.

## Control Flow
Support predicates check Kconfig, device capabilities, devlink driverinit params, eswitch mode, PF/SF role, and multiport state. Attach/rescan walks the protocol table, creates missing supported auxiliary devices, and resumes already-bound children. Detach walks in reverse, suspending or deleting children. Register/unregister toggle global disable flags and rescan under devlink and devcom component locks.

## Dependencies
Depends on the auxiliary bus, devlink params, mlx5 capability macros, eswitch helpers, LAG/multiport state, and mlx5 devcom locking.

## Integration Points
Core probe and reload paths call this file to expose or withdraw mlx5 child functions. `dpll.c` binds to the `.dpll` auxiliary device created here.

## Risks
Lock ordering is important: callers must hold the devlink instance lock while this code takes the devcom component lock. Predicate mistakes can expose unsupported child drivers or delete active ones. Partial `add_adev()` failure leaves later devices unprocessed in attach, while rescan records an error but keeps scanning.

## Test/Build Signals
Build depends on auxiliary bus and selected mlx5 subfeatures. Runtime signals include expected auxiliary devices under sysfs, successful devlink reload/rescan, correct enable/disable behavior for `enable_eth`, `enable_rdma`, and `enable_vnet`, and no stale child devices after unregister.
