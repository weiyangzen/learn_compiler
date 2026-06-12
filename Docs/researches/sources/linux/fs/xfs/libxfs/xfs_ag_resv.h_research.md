# Research: sources/linux/fs/xfs/libxfs/xfs_ag_resv.h

## Purpose
`xfs_ag_resv.h` declares the per-AG reservation interface and provides the inline mapping from reservation type to the corresponding `struct xfs_ag_resv` inside `struct xfs_perag`.

## Important APIs/data structures
- `xfs_ag_resv_free` releases perag reservation pools.
- `xfs_ag_resv_init` initializes reservation pools for an AG and transaction.
- `xfs_ag_resv_critical` and `xfs_ag_resv_needed` expose reservation health and unavailable-space calculations.
- `xfs_ag_resv_alloc_extent` and `xfs_ag_resv_free_extent` are allocator hooks for reservation accounting.
- `xfs_perag_resv` maps `XFS_AG_RESV_METADATA` to `pag_meta_resv` and `XFS_AG_RESV_RMAPBT` to `pag_rmapbt_resv`.

## Control flow
The inline `xfs_perag_resv` switch is the central dispatch path for reservation state. Callers pass an `enum xfs_ag_resv_type`; recognized reservation-backed types return a perag pool pointer, while unsupported types return `NULL`. The implementation file handles assertions and special cases for non-reservation types.

## Dependencies
The header depends on `struct xfs_perag`, `struct xfs_trans`, `struct xfs_alloc_arg`, `enum xfs_ag_resv_type`, and `xfs_extlen_t` definitions from surrounding XFS headers. It is intentionally small so allocation and geometry code can include it without pulling in implementation details.

## Integration points
Allocation code uses these declarations to preserve reserved blocks during space checks and update reservations after actual allocation/free. AG grow/shrink code calls init/free helpers while changing AG size. Geometry reporting calls `xfs_ag_resv_needed` to avoid reporting reserved metadata space as user-available.

## Risks
The `NULL` return for unsupported reservation types is safe only when callers either restrict the type or handle non-reservation cases before dereferencing. Adding a new reservation type requires updating this switch and the implementation accounting paths together. Header/API drift would surface as allocator build failures or, worse, incorrect reservation pool selection.

## Test/build signals
Build tests should compile all allocation users with reservation types enabled. Runtime signals include successful allocations with `XFS_AG_RESV_NONE`, metadata reservation, rmapbt reservation, AGFL reservation, and metafile reservation paths, confirming non-backed reservation types are handled before `xfs_perag_resv` dereference.
