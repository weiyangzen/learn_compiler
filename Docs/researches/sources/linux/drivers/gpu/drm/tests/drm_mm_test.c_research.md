# Research: sources/linux/drivers/gpu/drm/tests/drm_mm_test.c

## Purpose
This file tests the DRM range allocator `drm_mm`. It focuses on initialization, hole tracking, debug printing, aligned insertions across 32-bit and 64-bit ranges, and low/high insertion choices.

## Important APIs/data structures
- `insert_modes[]` maps local modes to `DRM_MM_INSERT_BEST`, `DRM_MM_INSERT_LOW`, `DRM_MM_INSERT_HIGH`, and `DRM_MM_INSERT_EVICT`.
- `assert_no_holes()`, `assert_one_hole()`, `assert_node()`, and `misalignment()` are local validators for allocator invariants.
- Tests exercise `drm_mm_init()`, `drm_mm_initialized()`, `drm_mm_clean()`, `drm_mm_for_each_hole()`, `drm_mm_reserve_node()`, `drm_mm_insert_node_generic()`, `drm_mm_remove_node()`, `drm_mm_print()`, and `drm_mm_takedown()`.

## Control flow
`drm_test_mm_init()` initializes a 4096-unit allocator, verifies the initial single hole, reserves the full range, verifies no holes, removes the node, and verifies the hole returns. `drm_test_mm_debug()` reserves two nodes and calls the debug printer to catch iterator failures. Alignment tests iterate descending powers of two, allocate nodes, insert them with required alignment, and clean up every allocated node. Low/high tests reserve two one-unit nodes, confirm holes follow them, insert a size-two node using the requested mode, and tear down.

## Dependencies
The suite depends on KUnit, DRM MM, DRM printer helpers, Linux allocation APIs, 64-bit division helpers, scheduler yielding, and integer bit macros.

## Integration points
`drm_mm` is a shared allocator used by graphics memory managers and address-space managers. These tests guard basic allocator contracts that many drivers assume: hole enumeration, reserved-node behavior, generic insertion, and alignment over large address spaces.

## Risks
Alignment tests allocate many nodes and cover high-order 64-bit addresses, so allocator or architecture changes can surface arithmetic overflow issues. Cleanup must remove every allocated node before `drm_mm_takedown()`; early failures jump to shared cleanup paths to preserve this invariant.

## Test/build signals
The KUnit suite name is `drm_mm` and includes init, debug, align32, align64, lowest, and highest tests. Passing tests indicate stable allocator invariants and debug traversal on representative small and large ranges.
