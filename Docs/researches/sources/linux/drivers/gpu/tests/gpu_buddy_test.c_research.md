# Research: sources/linux/drivers/gpu/tests/gpu_buddy_test.c

## Purpose

This file defines a KUnit suite for the generic GPU buddy allocator. It exercises allocation limits, exact-range allocation, contiguous fallback, clear/dirty block state, fragmentation behavior, offset alignment, and maximum-order edge cases.

## Important APIs/Data Structures

- `struct gpu_buddy` is initialized and finalized in each test.
- Allocation APIs under test include `gpu_buddy_init()`, `gpu_buddy_alloc_blocks()`, `gpu_buddy_free_list()`, `gpu_buddy_free_block()`, and `gpu_buddy_fini()`.
- Block inspection uses `gpu_buddy_block_offset()`, `gpu_buddy_block_size()`, `gpu_buddy_block_order()`, and `gpu_buddy_block_is_clear()`.
- Flags under test include `GPU_BUDDY_RANGE_ALLOCATION`, `GPU_BUDDY_CONTIGUOUS_ALLOCATION`, `GPU_BUDDY_CLEAR_ALLOCATION`, `GPU_BUDDY_TOPDOWN_ALLOCATION`, and `GPU_BUDDY_CLEARED`.
- `random_seed`, `GPU_RND_STATE`, and `gpu_random_order()` drive randomized range tests.
- `gpu_buddy_tests[]` registers all KUnit cases, including one slow fragmentation performance case.

## Control Flow

- `gpu_buddy_suite_init()` chooses a nonzero random seed and logs it.
- Each test initializes a buddy allocator with a selected total size and chunk size, performs allocations/frees into Linux lists, asserts invariants, then finalizes the allocator.
- Range tests allocate exact slices, randomized contiguous partitions, negative overlapping cases, and misaligned ranges.
- Clear-allocation tests free selected blocks as cleared, then validate clean versus dirty reuse and force-merge behavior.
- Contiguous and fragmentation tests intentionally create holes, alternating lists, and non-coalescing states to verify fallback paths.
- Alignment tests validate offset-aligned allocations and `subtree_max_alignment` propagation through free trees.

## Dependencies

- KUnit test framework and assertion macros.
- Linux GPU buddy allocator public header `<linux/gpu_buddy.h>`.
- Linux list, random, time, size, and prime-number helpers.
- Local `gpu_random.h` helpers for deterministic random ordering from a seed.

## Integration Points

- Built by `drivers/gpu/tests/Makefile` when `CONFIG_GPU_BUDDY_KUNIT_TEST` is enabled.
- Tests directly inspect some allocator internals such as `mm.avail`, `mm.max_order`, `mm.n_roots`, and free-tree roots.
- The suite provides regression coverage for allocator users across DRM/GPU drivers.

## Risks

- The slow fragmentation test uses a 4 GiB virtual allocator model and many operations; it may be expensive in constrained KUnit runs.
- Randomized tests are seeded at suite start, so failures need the logged seed for reproduction.
- Direct inspection of internal fields makes the tests sensitive to allocator implementation refactors.
- Some tests rely on allocation patterns and flags preventing coalescing exactly as implemented today.

## Test/Build Signals

- KUnit should report the `gpu_buddy` suite with all cases passing.
- Failure messages include allocation sizes, ranges, and seed information for randomized paths.
- Performance information is logged for fragmented allocation and reverse-ordered free scenarios.
- Build failures indicate public allocator API or internal field changes that require test updates.
