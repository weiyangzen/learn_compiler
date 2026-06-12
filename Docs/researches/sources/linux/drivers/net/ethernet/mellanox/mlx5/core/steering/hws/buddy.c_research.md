# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.c

## Purpose
`buddy.c` implements a compact buddy allocator used by HWS pools to allocate and free power-of-two memory/index segments. It tracks free segments per order using bitmaps.

## Important APIs and Data Structures
- `mlx5hws_buddy_create()` allocates a `struct mlx5hws_buddy_mem` and initializes per-order bitmaps and free counters.
- `mlx5hws_buddy_cleanup()` frees the bitmap arrays and counter array.
- `mlx5hws_buddy_alloc_mem()` allocates the smallest available segment at or above the requested order and splits larger blocks down to the requested order.
- `mlx5hws_buddy_free_mem()` coalesces with a free buddy while possible and marks the resulting segment free.
- Internal `hws_buddy_find_free_seg()` scans from requested order to max order and returns the first available segment.

## Control Flow
Initialization creates `max_order + 1` bitmap levels. Level `i` has `1 << (max_order - i)` bits. Only the top-level whole segment starts free. Allocation finds a free segment, clears it, then repeatedly descends orders, left-shifting the segment index and marking the sibling free. The returned segment is converted back to base-unit offset by shifting by the requested order. Freeing reverses that: it normalizes the segment by order, clears free siblings as it coalesces upward, then marks the final segment free.

## Dependencies
The implementation uses kernel allocation helpers, bitmap helpers, `find_first_bit()`, `test_bit()`, and `WARN()`. It includes `internal.h` and `buddy.h`.

## Integration Points
Higher-level HWS pools use this allocator to manage STE/STC ranges. Action STE pool allocation eventually depends on buddy chunk allocation through `mlx5hws_pool_chunk_alloc()`.

## Risks
- There is no internal locking; callers must serialize access.
- `1 << (...)` uses an `int` expression, so very large `max_order` values would be unsafe. Current pool limits must keep orders in a sane range.
- Freeing an invalid or double-freed segment can corrupt allocator state because the free path trusts inputs.
- Cleanup frees allocated arrays but not the `buddy` object itself; ownership is split between create/cleanup and the caller.

## Test/Build Signals
Allocator unit-style coverage should verify exact-fit allocation, split allocation, coalescing on free, exhaustion returning `-ENOMEM`, and reuse after free. Build warnings around shift width or bitmap sizing would be important regression signals.
