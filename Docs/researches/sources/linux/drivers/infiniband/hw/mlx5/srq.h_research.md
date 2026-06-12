# Research: sources/linux/drivers/infiniband/hw/mlx5/srq.h

## Purpose
`srq.h` defines the mlx5 SRQ command interface and core SRQ tracking structures shared by `srq.c`, `srq_cmd.c`, and QP code.

## Important APIs/Data Structures
- SRQ flags: `MLX5_SRQ_FLAG_ERR`, `MLX5_SRQ_FLAG_WQ_SIG`, and `MLX5_SRQ_FLAG_RNDV`.
- `struct mlx5_srq_attr` carries firmware-facing SRQ parameters: type, flags, queue sizing, page sizing, SRQ number, XRC domain, page offset, CQ/PD, low watermark, user index, doorbell record, PAS array/umem, tag-matching fields, and UID.
- `struct mlx5_core_srq` begins with `struct mlx5_core_rsc_common`, then stores SRQ number, limits, WQE shift, event callback, and UID.
- `struct mlx5_srq_table` contains the notifier and xarray used to resolve SRQ numbers during async events.
- Declares `mlx5_cmd_create_srq`, `mlx5_cmd_destroy_srq`, `mlx5_cmd_query_srq`, `mlx5_cmd_arm_srq`, `mlx5_cmd_get_srq`, `mlx5_init_srq_table`, and `mlx5_cleanup_srq_table`.

## Control Flow
- This header has no executable control flow. It defines the data passed from verbs-level SRQ setup to firmware command builders and the public lifecycle/query/arm functions implemented in `srq_cmd.c`.

## Dependencies
- Uses mlx5 resource-common definitions and RDMA `ib_umem` through included translation units.
- Forward-declares `struct mlx5_ib_dev` to avoid pulling the full device header into every consumer.

## Integration Points
- `srq.c` fills `mlx5_srq_attr` and calls the command APIs declared here.
- `srq_cmd.c` implements the command APIs and owns the SRQ xarray/notifier table.
- `qp.c` consumes `struct mlx5_core_srq` fields indirectly through `to_msrq(...)->msrq.srqn` when binding QPs to SRQs.

## Risks
- `struct mlx5_core_srq` requires `common` to be first, enabling casts to resource-common state; changing field order would break refcount/event handling.
- `mlx5_srq_attr` encodes both legacy SRQ context and newer RMP/XRQ/XRC variants, so field interpretation must match `srq_cmd.c` dispatch.
- UID and user-index fields are security/isolation-sensitive for user-created objects.

## Test/Build Signals
- Build success validates consistent struct field usage across `srq.c` and `srq_cmd.c`.
- Runtime signals include SRQ event lookup through `mlx5_srq_table`, correct SRQ number assignment, and balanced refcount completion during destroy.
