# Research: sources/linux/drivers/infiniband/hw/mlx5/umr.h

## Purpose
This header declares the mlx5 RDMA UMR support surface used to initialize UMR resources and to reprogram memory keys, page lists, translation offsets, page sizes, and DMA-buf mappings.

## Important APIs/Data Structures
- `mlx5r_umr_resource_init()` / `mlx5r_umr_resource_cleanup()` and `mlx5r_umr_init()` / `mlx5r_umr_cleanup()` manage driver-level UMR state.
- `mlx5r_umr_can_load_pas()` validates whether a device can load physical address segment lists through UMR for a given memory length.
- `mlx5r_umr_can_reconfig()` checks whether access flag transitions can be done through UMR based on atomic and relaxed-ordering capabilities.
- `mlx5r_umr_get_xlt_octo()` converts byte counts to UMR translation octowords with 64-byte alignment.
- `struct mlx5r_umr_context` carries CQ completion status for synchronous UMR work.
- `struct mlx5r_umr_wqe` describes the UMR WQE layout: control segment, mkey segment, and data segment.

## Control Flow
The header has no standalone runtime path. Inline helpers gate later UMR users before they post work requests: unsupported entity-size/page-size or relaxed-ordering/atomic cases return false early, while accepted cases flow into the UMR update functions declared at the end of the file.

## Dependencies
- Includes `mlx5_ib.h` for mlx5 RDMA device, MR, and capability macros.
- Uses RDMA access flags such as `IB_ACCESS_REMOTE_ATOMIC` and `IB_ACCESS_RELAXED_ORDERING`.
- Depends on mlx5 device capability queries through `MLX5_CAP_GEN()`.
- Uses kernel alignment and page-size macros.

## Integration Points
- Consumed by `wr.c` for UMR WQE sizing and by mlx5 MR code that invokes the declared update/revoke/reregistration helpers.
- Encodes hardware capability quirks so upper MR registration paths can choose UMR or fallback flows.
- The exported UMR update functions integrate with mlx5 mkey allocation and page-list translation code outside this file.

## Risks
- Capability interpretation is hardware-specific; a missed condition can post UMRs that firmware rejects or cannot safely execute.
- The maximum translation offset rules differ for extended offset support, so large MR registrations depend on these checks.
- Access reconfiguration logic must stay consistent with the implementation of UMR mkey masks.

## Test/Build Signals
- Build coverage comes from mlx5 RDMA objects including this header.
- Runtime signal is successful MR registration/reregistration, DMA-buf page-size updates, and absence of UMR firmware syndromes on devices with varied capability bits.
