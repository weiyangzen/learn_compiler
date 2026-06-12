# Research: sources/linux/drivers/gpu/drm/drm_buddy.c

## Purpose

This file contains DRM-specific printing helpers for the generic GPU buddy allocator. It formats allocator block and free-list state through `struct drm_printer` for debugfs, logs, or other DRM diagnostics.

## Important APIs/Data Structures

- `drm_buddy_block_print()` prints the offset range and size for a single `struct gpu_buddy_block`.
- `drm_buddy_print()` prints allocator-wide chunk size, total size, available space, clear-available space, and free block counts by order.
- The helpers consume `struct gpu_buddy`, `struct gpu_buddy_block`, and the allocator's `free_trees` indexed by free-tree type and order.
- `for_each_free_tree()` and `rbtree_postorder_for_each_entry_safe()` are used to count free blocks in each red-black tree.

## Control Flow

- `drm_buddy_block_print()` computes `start` with `gpu_buddy_block_offset()` and `size` with `gpu_buddy_block_size()`, then prints a half-open address range.
- `drm_buddy_print()` first prints high-level allocator totals, then loops from `mm->max_order` down to order zero.
- For each order, it walks every free tree, asserts that each block is free with `BUG_ON(!gpu_buddy_block_is_free(block))`, counts blocks, converts aggregate free bytes into KiB or MiB, and prints the result.

## Dependencies

- Generic GPU buddy allocator declarations from `<linux/gpu_buddy.h>`.
- DRM printer infrastructure from `<drm/drm_print.h>`.
- Kernel rbtree iteration and size constants such as `SZ_1M`.

## Integration Points

- DRM memory managers and drivers can call these helpers from debugfs show functions or diagnostic paths to expose buddy allocator state.
- The file does not allocate or mutate allocator state; it is a presentation layer over the generic allocator.
- Exported symbols allow other DRM modules to reuse the formatting consistently.

## Risks

- `drm_buddy_print()` uses `BUG_ON()` if a block in a free tree is not marked free. That is useful for catching corruption but can crash the kernel from a diagnostic path.
- Output accuracy depends on the caller providing a stable allocator view. This file does not take allocator locks.
- Large allocators with many free blocks can produce costly debug output because every free block is visited for counting.

## Test/Build Signals

- Build signal is successful export of `drm_buddy_block_print()` and `drm_buddy_print()` under the module description "DRM-specific GPU Buddy Allocator Print Helpers".
- Runtime signal is sane debug output showing totals and per-order block counts that match allocator operations.
- Corruption testing should confirm that non-free blocks in free trees trigger the explicit invariant check.
