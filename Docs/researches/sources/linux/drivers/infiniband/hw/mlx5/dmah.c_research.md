# Research: sources/linux/drivers/infiniband/hw/mlx5/dmah.c

## Purpose
This file implements mlx5 RDMA DMAH operations, specifically validating PCIe TPH-related fields and allocating or releasing a mlx5 steering tag index when optional steering tag data is supplied.

## Important APIs/Data Structures
- `mlx5_ib_alloc_dmah()` is the `.alloc_dmah` operation. It requires processing hint (`IB_DMAH_PH_EXISTS`) and treats CPU ID plus memory type as an all-or-nothing optional steering-tag pair.
- `mlx5_ib_dealloc_dmah()` is the `.dealloc_dmah` operation and releases the mlx5 steering tag index if one was allocated.
- `mlx5_ib_dev_dmah_ops` exposes the two operations to the RDMA device.
- `struct mlx5_ib_dmah` stores `st_index`, accessed through `to_mdmah()`.

## Control Flow
Allocation first checks that PH exists because PCIe TPH requires it. If either CPU ID or memory type is present, both must be present; then `mlx5_st_alloc_index()` creates a steering tag index keyed by memory type and CPU ID. Deallocation checks the valid fields and calls `mlx5_st_dealloc_index()` only when CPU ID was provided, which is the same condition indicating steering-tag allocation.

## Dependencies
The implementation depends on RDMA uverbs standard types, Linux PCI TPH support, mlx5 IB private types, and mlx5 core steering-tag helpers `mlx5_st_alloc_index()` and `mlx5_st_dealloc_index()`.

## Integration Points
The file integrates with RDMA core through `struct ib_device_ops`. Userspace-supplied DMAH attributes are validated by the RDMA core and then refined here for mlx5 hardware constraints. The resulting `st_index` can be used by other mlx5 paths that need a TPH steering tag.

## Risks
The deallocation condition relies on `IB_DMAH_CPU_ID_EXISTS` rather than testing a separate local allocated flag; this is safe only if allocation and valid fields remain coupled. Partial steering-tag attributes correctly fail, but future fields could need updated validation. A failure from `mlx5_st_alloc_index()` aborts allocation and must leave no partially initialized hardware state.

## Test/Build Signals
Build signals include availability of `linux/pci-tph.h` and mlx5 steering-tag symbols. Runtime tests should cover missing PH returning `-EINVAL`, partial ST data returning `-EINVAL`, successful allocation with complete ST data, and release invoking `mlx5_st_dealloc_index()`.
