# Research: sources/linux/fs/xfs/libxfs/xfs_alloc.h

## Purpose
`xfs_alloc.h` is the public header for XFS allocation and free-space management. It defines allocation argument state, allocator flags, reservation-aware free APIs, AGF/AGFL helpers, btree query callbacks, deferred free item structures, autoreap state, and initialization/teardown hooks for extent-free intent caches.

## Important APIs/data structures
- `struct xfs_alloc_arg` carries transaction, mount, AG buffer, perag, target/output block numbers, length constraints, alignment, locality range, minleft/total accounting, datatype flags, owner info, and reservation type.
- Allocation flags for freelist preparation include `XFS_ALLOC_FLAG_TRYLOCK`, `FREEING`, `NORMAP`, `NOSHRINK`, `CHECK`, and `TRYFLUSH`.
- Datatype flags include `XFS_ALLOC_USERDATA`, `XFS_ALLOC_INITIAL_USER_DATA`, and `XFS_ALLOC_NOBUSY`.
- Public allocation functions are `xfs_alloc_vextent_this_ag`, `xfs_alloc_vextent_near_bno`, `xfs_alloc_vextent_exact_bno`, `xfs_alloc_vextent_start_ag`, and `xfs_alloc_vextent_first_ag`.
- Freeing interfaces include `__xfs_free_extent`, inline `xfs_free_extent`, `xfs_free_ag_extent`, and `xfs_free_extent_later`.
- Deferred free state is represented by `struct xfs_extent_free_item` and `struct xfs_alloc_autoreap`.

## Control flow
Callers fill `struct xfs_alloc_arg` with minimum/maximum length, transaction, mount, owner, reservation, and target information, then choose an allocation mode. On success, the implementation fills `fsbno`, `agbno`, and `len`; on failure, `fsbno` is `NULLFSBLOCK` or `agbno` is `NULLAGBLOCK`. Free callers pass an AG-relative extent and owner/reservation information either for immediate freeing or deferred transaction completion.

## Dependencies
The header forward-declares core XFS types and depends on allocation btree record definitions, owner info, reservation enums, transaction types, and btree query types from other XFS headers. It also exposes `xfs_alloc_wq` and `xfs_extfree_item_cache`, tying allocation to workqueue and slab initialization.

## Integration points
This header is consumed by block mapping, extent freeing, rmap/refcount code, AG grow/shrink, scrub/repair, and btree split/join code. The AGFL helpers bridge allocation logic with low-level free-space btree block allocation. Query helpers provide scrub and repair with a consistent way to inspect free-space records.

## Risks
`struct xfs_alloc_arg` has many interdependent fields; missing initialization of alignment, prod/mod, reservation type, owner info, or perag ownership can cause wrong allocation behavior or assertions. Freeing with an incorrect owner or reservation type can desynchronize rmap and fdblock accounting. Deferred free flags must remain in sync with intent recovery semantics, especially realtime and skip-discard handling.

## Test/build signals
Compile tests should cover all users of the allocation prototypes and static inline wrapper. Runtime tests should check each allocation mode, reservation types, AGFL get/put, free-later intents, realtime free flags, query range/all behavior, and `xfs_alloc_has_records` outcomes. ABI-like internal checks include ensuring allocation callers treat `NULLFSBLOCK` as failure even when the function returns zero.
