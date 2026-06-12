# Research: sources/linux/tools/testing/vma/tests/merge.c

## Purpose
This file is a user-space VMA merge test suite for Linux memory-management helper behavior. It exercises new-range merges, existing-VMA modifications, expansion, shrink, anon_vma propagation, sticky flag inheritance, `vm_ops->close` constraints, allocation-failure cleanup, and iterator positioning.

## Important APIs/Data Structures
Key helpers are `merge_new()`, `expand_existing()`, `vmg_set_range()`, `vmg_set_range_anon_vma()`, and `try_merge_new_vma()`. The tests center on `struct vma_merge_struct`, `struct mm_struct`, `struct vm_area_struct`, `VMA_ITERATOR`, `vma_flags_t`, dummy `anon_vma`/`anon_vma_chain` objects, and dummy `vm_operations_struct` close hooks.

## Control Flow
`run_merge_tests()` registers focused tests through the local `TEST()` macro. The tests allocate/link VMAs into the maple tree, configure a `vma_merge_struct`, call merge/modify/expand APIs, then assert resulting ranges, offsets, flags, anon_vma state, map counts, and iterator state. Larger tests iterate all sticky-flag permutations and repeatedly cleanup/reseed the same `mm_struct` for distinct merge shapes.

## Dependencies
The file depends on VMA test harness helpers such as `alloc_vma()`, `alloc_and_link_vma()`, `attach_vma()`, `cleanup_mm()`, `detach_free_vma()`, `vma_set_dummy_anon_vma()`, `reset_dummy_anon_vma()`, and assertion macros. It calls kernel-derived APIs including `vma_merge_new_range()`, `merge_existing()`, `vma_expand()`, `vma_shrink()`, `vma_modify_flags()`, and `vma_merge_extend()`.

## Integration Points
This suite integrates with the VMA user-space shim and validates behavior expected by kernel `mm` VMA merge logic. It is consumed by the surrounding VMA test runner, which includes this file and supplies the `TEST()` macro and cleanup facilities.

## Risks
The tests assume exact merge state names (`VMA_MERGE_SUCCESS`, `VMA_MERGE_NOMERGE`, `VMA_MERGE_ERROR_NOMEM`) and internal fields of `struct vma_merge_struct`; kernel refactors can break the harness even when behavior is still valid. The failure-injection paths rely on global dummy state such as `fail_prealloc`, so cleanup must reset shared state consistently.

## Test/Build Signals
Useful signals are all `run_merge_tests()` cases passing, expected `mm.map_count` values after merge/delete operations, successful maple-tree cleanup, and no leaked dummy anon_vma state after preallocation failures. Build failures usually indicate drift between the user-space shim and kernel VMA internals.
