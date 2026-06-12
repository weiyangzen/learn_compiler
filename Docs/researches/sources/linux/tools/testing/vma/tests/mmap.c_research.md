# Research: sources/linux/tools/testing/vma/tests/mmap.c

## Purpose
This file contains a focused test for `__mmap_region()` behavior in the VMA user-space harness. It verifies that new mappings are inserted at requested addresses and that adjacent compatible mappings are merged into fewer VMAs with correct offsets.

## Important APIs/Data Structures
The central API is `__mmap_region()`. The test uses `struct mm_struct`, `struct vm_area_struct`, `VMA_ITERATOR`, `for_each_vma()`, `vma_flags_t`, `mk_vma_flags()`, and `current->mm`.

## Control Flow
`test_mmap_region_basic()` initializes an empty `mm_struct`, assigns it to `current->mm`, maps two disjoint regions, then maps two adjacent regions that should merge into those ranges. It checks return addresses, asserts `mm.map_count == 2`, walks the tree, verifies the final start/end/pgoff values, and calls `cleanup_mm()`.

## Dependencies
The test depends on the VMA shim providing `current`, `__mmap_region()`, maple-tree iteration, VMA allocation/merge behavior, and assertion macros. It also depends on the flag helpers for constructing read/write and may-read/may-write flags.

## Integration Points
`run_mmap_tests()` registers the test through `TEST(mmap_region_basic)`. This file is intended to be included by the VMA test runner rather than built as a standalone translation unit.

## Risks
Because it checks exact addresses and page offsets, any change in `__mmap_region()` alignment or merge policy will surface as a hard assertion. The test also assumes `current->mm` is a mutable harness object and not a real kernel task context.

## Test/Build Signals
The primary signal is that `mmap_region_basic` passes with exactly two VMAs: `0x300000-0x306000` at pgoff `0x300` and `0x24d000-0x253000` at pgoff `0x24d`. Build issues point to mismatches in the user-space VMA shim or mmap helper declarations.
