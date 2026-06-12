# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_buddy.c

## Purpose
`dr_buddy.c` implements a bitmap-based buddy allocator used by SWS ICM memory pools. It tracks free segments by order, allocates the smallest suitable segment, splits larger segments, and merges buddies on free.

## Important APIs and Data Structures
- Public APIs are `mlx5dr_buddy_init()`, `mlx5dr_buddy_cleanup()`, `mlx5dr_buddy_alloc_mem()`, and `mlx5dr_buddy_free_mem()`.
- The allocator state lives in `struct mlx5dr_icm_buddy_mem`, including `max_order`, per-order bitmaps, per-order free counts, and list linkage.
- Per-order bitmaps represent free blocks at that order; `num_free[order]` avoids scanning empty orders.

## Control Flow
Initialization allocates arrays for all orders, allocates a bitmap for each order, marks the single maximum-order block free, and sets its free count. Allocation searches from requested order upward, clears the chosen block, then repeatedly splits down to the requested order by marking sibling blocks free. Free shifts the segment to the requested order and merges upward while the sibling bit is set, then marks the resulting coalesced block free.

## Dependencies
- Includes `dr_types.h` for `struct mlx5dr_icm_buddy_mem`.
- Uses Linux bitmap allocation and bit operations.
- Used by `dr_icm_pool.c` for ICM chunk allocation and deferred reuse.

## Integration Points
- ICM pools create one buddy allocator per SW ICM memory region.
- Chunk free from the pool eventually calls `mlx5dr_buddy_free_mem()` after steering synchronization.
- Cleanup removes the buddy from its pool list and frees all bitmap state.

## Risks
- The allocator assumes callers pass matching segment/order pairs on free; wrong order values can corrupt free maps.
- `mlx5dr_buddy_cleanup()` calls `list_del()` and therefore assumes the buddy has been linked.
- Allocation uses `WARN()` when free counts and bitmaps disagree, indicating allocator state corruption.

## Test and Build Signals
- Unit-style tests should allocate/free all orders, verify split/merge behavior, and exhaust the allocator.
- Stress tests through `dr_icm_pool.c` should catch segment/order mismatches and buddy destruction with no used memory.
