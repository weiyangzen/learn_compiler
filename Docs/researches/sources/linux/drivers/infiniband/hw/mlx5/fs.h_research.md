# Research: sources/linux/drivers/infiniband/hw/mlx5/fs.h

## Purpose
This header declares mlx5 IB flow steering initialization and cleanup helpers. It also provides the inline cleanup routine that tears down steering anchors, RDMA transport flow-priority arrays, and the per-device flow database.

## Important APIs/Data Structures
- `mlx5_ib_fs_init()` allocates and initializes the per-device flow database and installs flow device ops.
- `mlx5_ib_fs_cleanup_anchor()` destroys persistent steering-anchor resources.
- `mlx5_ib_fs_cleanup()` is an inline full cleanup helper that calls anchor cleanup, frees per-priority per-port RDMA transport arrays, and frees `dev->flow_db`.

## Control Flow
The inline cleanup first removes steering anchor resources because anchor flow tables can outlive userspace anchor object destruction. It then loops over `MLX5_RDMA_TRANSPORT_BYPASS_PRIO` entries for RX and TX transport arrays and frees each per-port allocation before freeing the top-level flow database.

## Dependencies
The header includes `mlx5_ib.h` for `struct mlx5_ib_dev`, `dev->flow_db`, and priority constants. It depends on `fs.c` to implement initialization and anchor cleanup.

## Integration Points
Device bring-up calls `mlx5_ib_fs_init()`, while device teardown calls `mlx5_ib_fs_cleanup()`. The cleanup behavior is tied to the steering anchor UAPI: userspace may hold table references, so only final RDMA device destruction is allowed to release all anchor flow tables.

## Risks
The inline cleanup assumes `dev->flow_db` was successfully allocated and initialized. Callers must only invoke it after successful `mlx5_ib_fs_init()`, or guard failures externally. The ordering is important because anchor resources can reference flow tables inside the flow database.

## Test/Build Signals
Build signals include consumers successfully including this header and linking to `mlx5_ib_fs_init()` and `mlx5_ib_fs_cleanup_anchor()`. Runtime validation should initialize and clean up devices with and without steering anchors and with multiple RDMA transport priorities allocated.
