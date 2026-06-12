# Research: sources/linux/drivers/gpu/buddy.c

## Purpose

`buddy.c` implements a generic page-based buddy allocator for GPU memory. It manages a byte range divided into power-of-two blocks, supports clear/dirty free pools, range-limited allocation, top-down allocation, contiguous allocation, offset-aligned allocation, trimming, freeing, state reset, and debug printing. The allocator is exported for GPU and DRM memory-management users.

## Important APIs/Data Structures

The file uses `struct gpu_buddy` and `struct gpu_buddy_block` from `<linux/gpu_buddy.h>`. A manager tracks total size, available bytes, clear-available bytes, chunk size, max order, root blocks, and two-dimensional free trees indexed by clear/dirty state and order.

Each block stores order, offset, state, clear bit, parent/child links, list links, an RB-tree node, and `subtree_max_alignment`. Free blocks live in red-black trees sorted by offset. The augmented RB callbacks maintain the maximum offset alignment in each subtree so aligned allocations can find a suitable block without scanning all nodes.

Exported APIs include `gpu_buddy_init()`, `gpu_buddy_fini()`, `gpu_buddy_reset_clear()`, `gpu_buddy_free_block()`, `gpu_buddy_free_list()`, `gpu_buddy_block_trim()`, `gpu_buddy_alloc_blocks()`, `gpu_buddy_block_print()`, and `gpu_buddy_print()`.

## Control Flow

Initialization validates size and chunk size, rounds size down to the chunk, allocates clear/dirty free-tree arrays, splits non-power-of-two memory into power-of-two root blocks, and inserts each root into the dirty free tree. Module initialization creates a slab cache for block objects.

Allocation enters through `gpu_buddy_alloc_blocks()`. It validates alignment and range limits, normalizes size based on flags, chooses an allocation order, and repeatedly asks `__gpu_buddy_alloc_blocks()` for blocks until the requested page count is satisfied. Depending on flags, allocation chooses a range-biased DFS, an offset-aligned RB-tree search, or the normal free-tree path. Blocks are split downward until the desired order is reached, then marked allocated, removed from free trees, charged against `avail` and `clear_avail`, and added to the output list. Contiguous allocations can fall back to `__alloc_contig_try_harder()`, and oversized contiguous requests can attempt range assembly from neighboring blocks.

Freeing marks allocated blocks free and merges with a free buddy when the clear/dirty state is compatible, unless forced merge is requested. Forced merge is used to coalesce mixed clear/dirty free blocks when allocation needs larger blocks. `gpu_buddy_reset_clear()` force-merges roots and migrates free blocks between clear and dirty trees while updating clear accounting. `gpu_buddy_block_trim()` temporarily frees a single larger allocation and reallocates a smaller subrange from it.

## Dependencies

The implementation depends on kernel BUG/WARN helpers, kmem cache allocation, RB-tree augmentation, lists, sizes, module lifecycle, kmemleak tracing, and optional KUnit failure reporting through `CONFIG_KUNIT`. Public types and flag definitions come from `<linux/gpu_buddy.h>`.

## Integration Points

The top-level GPU Makefile builds this file when `CONFIG_GPU_BUDDY` is enabled. DRM selects it through `CONFIG_DRM_BUDDY`; GPU memory managers can allocate and free physical or virtual memory ranges by managing lists of `gpu_buddy_block` objects. KUnit integration marks allocator assertions as test failures when enabled.

## Risks

Correct accounting is critical: `avail` and `clear_avail` must change exactly when blocks move between allocated, free, clear, and dirty states. RB-tree augmentation must stay correct during insertion and removal or offset-aligned allocation may miss valid blocks. Mixed clear/dirty states intentionally inhibit normal merging; forced merge paths must update clear accounting to avoid double counting. Range and contiguous allocation paths perform DFS splitting and error rollback, so partial allocations must be freed or preserved consistently. The file contains duplicated-looking documentation and a suspicious duplicated function signature fragment around `get_maxblock`; that area should receive compile coverage.

## Test/Build Signals

Build signals include successful compilation of `buddy.o` under `CONFIG_GPU_BUDDY` and module init creating the `gpu_buddy_block` slab cache. KUnit with `CONFIG_GPU_BUDDY_KUNIT_TEST` should cover allocation, free, trim, range, contiguous, clear/dirty, and assertion behavior. Runtime signals include successful `gpu_buddy_print()` accounting, no WARN/BUG from allocator assertions, and stable behavior under fragmentation-heavy GPU memory workloads.
