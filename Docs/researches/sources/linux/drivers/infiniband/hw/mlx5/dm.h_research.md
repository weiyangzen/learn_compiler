# Research: sources/linux/drivers/infiniband/hw/mlx5/dm.h

## Purpose
This header defines mlx5-specific RDMA device memory objects and declares the DM uverbs/device-ops integration. It covers both MEMIC device memory and software ICM allocations used by flow steering and related hardware features.

## Important APIs/Data Structures
- `struct mlx5_ib_dm` is the common base around `struct ib_dm`, tracking mlx5 UAPI type, device address, and size.
- `struct mlx5_ib_dm_memic` extends the base with a mmap entry, operation-address xarray, lock, reference count, and original requested length.
- `struct mlx5_ib_dm_op_entry` stores a mapped MEMIC operation address, mmap entry, owning MEMIC object, and operation id.
- `struct mlx5_ib_dm_icm` extends the base with an object id for software ICM allocations.
- `to_mdm()`, `to_memic()`, and `to_icm()` convert generic `ib_dm` objects to mlx5 wrappers.
- `mlx5_ib_dev_dm_ops` and `mlx5_ib_dm_defs` declare the device ops and UAPI definitions provided by `dm.c`.

## Control Flow
The header does not execute logic, but its types model the control flow in `dm.c`: allocation returns one of the wrapper types, mmap cleanup uses the stored mmap flag to identify base MEMIC versus operation mapping, and deallocation dispatches by `type`.

## Dependencies
It includes `mlx5_ib.h` for core mlx5 IB types, mmap entries, and RDMA core definitions. It also exposes command deallocation helpers for MEMIC base and operation allocations.

## Integration Points
The header is consumed by the mlx5 IB DM implementation, MR registration code that needs DM objects, and mmap cleanup paths that need `mlx5_ib_dm_mmap_free()`. The exported ops table lets RDMA core route `alloc_dm`, `dealloc_dm`, and `reg_dm_mr` into mlx5 code.

## Risks
The conversion helpers depend on exact embedding layout; callers must dispatch by object type before using MEMIC- or ICM-specific helpers. MEMIC operation entries share object lifetime through `kref`, so any new code must maintain reference balancing with mmap entry removal.

## Test/Build Signals
Build coverage should verify all declared symbols are defined and users see consistent structure layouts. Functional checks should include MEMIC allocation and mmap cleanup, MEMIC operation mapping cleanup, and software ICM allocation/deallocation for each supported UAPI type.
