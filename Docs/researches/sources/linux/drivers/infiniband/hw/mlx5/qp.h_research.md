# Research: sources/linux/drivers/infiniband/hw/mlx5/qp.h

## Purpose
`qp.h` is the local interface for mlx5 IB QP/resource tracking operations. It exposes the QP table data structure and the firmware-command wrappers used by higher-level QP, SRQ, UMR, and resource paths.

## Important APIs/Data Structures
- `struct mlx5_qp_table` stores a notifier block, DCT xarray, radix-tree lock, and radix tree used to resolve QP/RQ/SQ resources from async hardware events.
- Lifecycle APIs: `mlx5_init_qp_table` and `mlx5_cleanup_qp_table`.
- Core QP/DCT APIs: `mlx5_core_create_dct`, `mlx5_qpc_create_qp`, `mlx5_core_qp_modify`, `mlx5_core_destroy_qp`, `mlx5_core_destroy_dct`, `mlx5_core_qp_query`, and `mlx5_core_dct_query`.
- Tracked RQ/SQ APIs: `mlx5_core_create_rq_tracked`, `mlx5_core_destroy_rq_tracked`, `mlx5_core_create_sq_tracked`, and `mlx5_core_destroy_sq_tracked`.
- Shared resource ref APIs: `mlx5_core_res_hold` and `mlx5_core_res_put`.
- Miscellaneous exported helpers: delay-drop configuration, XRCD allocation/deallocation, QP counter binding, QP event workqueue init/cleanup, and `mlx5r_ib_rate`.

## Control Flow
- This header does not implement control flow, but it defines the boundary between high-level verbs logic in `qp.c` and command/event tracking in `qpc.c`.
- Users of tracked RQ/SQ/QP resources create firmware objects, register them in the shared resource table, and later destroy/unregister them through these declarations.

## Dependencies
- Forward-declares `struct mlx5_ib_dev` and references mlx5 core QP/DCT/resource types supplied by included translation units.
- Depends on RDMA core types such as `struct ib_qp` and `struct rdma_counter` through users that include the broader mlx5 IB headers before or alongside this file.

## Integration Points
- `qp.c` consumes most declarations for QP create/modify/query/destroy and counter/rate helpers.
- `qpc.c` implements the low-level command wrappers and event table management declared here.
- `srq_cmd.c` includes this header for shared resource reference release via `mlx5_core_res_put`.
- `umr.c` indirectly depends on the QP event and creation paths exposed through this module because UMR uses `MLX5_IB_QPT_REG_UMR` QPs.

## Risks
- The `struct mlx5_qp_table` radix tree uses composite keys with resource type shifted into the resource number; callers must use matching resource type values or async events will not resolve correctly.
- DCT resources are tracked in an xarray separate from the radix tree, so DCT event and destruction logic must not assume the normal QP path.
- Since this is a local header, signature changes require coordinated edits in several large files and can easily miss raw RQ/SQ or SRQ interactions.

## Test/Build Signals
- Build success requires all declared functions to match definitions in `qpc.c`/`qp.c`.
- Runtime signals are successful notifier registration, async QP/RQ/SQ/DCT event dispatch, and refcount completion during destroy paths.
