# Research: sources/linux/drivers/infiniband/hw/mlx5/mlx5_ib.h

## Purpose

`mlx5_ib.h` is the central private header for the mlx5 RDMA driver. It defines driver-private objects layered around RDMA core objects, capability and mmap constants, profile/stage infrastructure, conversion helpers, subsystem state containers, and cross-file function prototypes used by the mlx5 RDMA implementation.

## Important APIs and Data Structures

- Logging macros `mlx5_ib_dbg()`, `mlx5_ib_warn()`, `mlx5_ib_err()`, and `mlx5_ib_log()` standardize device-scoped messages.
- Page-size helpers and macros wrap `__mlx5_umem_find_best_quantized_pgoff()` and define mlx5 command page-size/offset selection behavior.
- Core object wrappers include `mlx5_ib_ucontext`, `mlx5_ib_pd`, `mlx5_ib_qp`, `mlx5_ib_cq`, `mlx5_ib_srq`, `mlx5_ib_mr`, `mlx5_ib_mw`, `mlx5_ib_rwq`, `mlx5_ib_rwq_ind_table`, and `mlx5_ib_flow_action`.
- `struct mlx5_ib_gsi_qp` defines the GSI wrapper state implemented in `gsi.c`.
- `struct mlx5_ib_resources`, `struct umr_common`, `struct mlx5_ib_flow_db`, `struct mlx5_ib_delay_drop`, `struct mlx5_ib_multiport_info`, `struct mlx5_roce`, `struct mlx5_ib_port`, and `struct mlx5_ib_dev` aggregate driver-wide subsystems.
- `enum mlx5_ib_stages`, `struct mlx5_ib_stage`, and `struct mlx5_ib_profile` define the staged init/cleanup model used in `main.c`.
- Inline `to_*()` helpers map RDMA core objects back to mlx5 private objects.

## Control Flow

As a header, this file does not own runtime flow, but it shapes control flow across the driver. `main.c` consumes the stage enum and profile structures to run initialization and cleanup. QP, CQ, SRQ, MR, GSI, MAD, representor, MACsec, ODP, and data-direct modules use prototypes here to call each other without exposing implementation details. Inline helpers centralize object conversion and feature tests such as ODP MR detection, dmabuf MR detection, QP1 identification, user-index validation, LAG affinity selection, real-time timestamp support, ATS need checks, and SMI port mapping.

## Dependencies

The header includes RDMA core, uverbs, mlx5 core, CQ, QP, flow steering, transport object, and local headers `srq.h`, `qp.h`, and `macsec.h`. It conditionally exposes ODP and MACsec fields or stubs based on configuration. Many declarations refer to functions implemented outside the listed subset, but the listed files rely on the same structures and prototypes to compile together.

## Integration Points

Every listed `.c` file includes this header directly or indirectly. `gsi.c` uses GSI structures and prototypes; `ib_rep.c` uses `struct mlx5_ib_dev`, profiles, and add/remove helpers; `ib_virt.c` uses `to_mdev()` and VF prototypes; `macsec.c` uses `struct mlx5_ib_dev` and `set_roce_addr()`; `mad.c` exposes query and MAD functions declared here; `main.c` defines many of the declared symbols; and `mem.c` implements the PAS/page-offset helpers declared here.

## Risks

Because this header is the shared ABI inside the driver, layout changes to private objects can affect many modules at once. Conditional fields such as MACsec `reserved_gids` must match conditional code in implementation files. Inline helpers often assume valid object embedding and valid configuration state; misuse can become memory corruption rather than a clean error. The large prototype surface also makes stale declarations a build risk when refactoring implementation files.

## Test and Build Signals

The strongest build signal is compiling all mlx5 RDMA objects with multiple configurations: ODP enabled/disabled, MACsec enabled/disabled, eswitch enabled/disabled, and user access enabled/disabled. Runtime signals come indirectly through the modules using these structures: device probe, QP/CQ/SRQ/MR lifecycle, GSI QP1 behavior, MAD queries, RoCE GID programming, representor devices, mmap objects, and staged cleanup. Static analysis should pay special attention to container conversions, conditional members, and lock/refcount fields documented in the structures.
