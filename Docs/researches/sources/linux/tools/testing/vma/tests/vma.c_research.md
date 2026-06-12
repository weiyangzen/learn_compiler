# Research: sources/linux/tools/testing/vma/tests/vma.c

## Purpose
This file validates generic VMA helper behavior: copying and merging VMAs plus the bitmap-backed `vma_flags_t` API. It is especially concerned with compatibility between legacy `vm_flags_t` word flags and the newer structured VMA flag representation.

## Important APIs/Data Structures
Important functions include `compare_legacy_flags()`, `copy_vma()`, `legacy_to_vma_flags()`, `vma_flags_to_legacy()`, `vma_flags_set()`, `vma_flags_clear()`, `vma_flags_test_*()`, `vma_flags_diff_pair()`, `vma_flags_and*()`, `append_vma_flags()`, and `vma_flags_count()`. Data structures include `struct vm_area_struct`, `struct vm_area_desc`, `vma_flags_t`, `vm_flags_t`, `mm_struct`, and `VMA_ITERATOR`.

## Control Flow
`run_vma_tests()` registers copy and flag tests. The copy test first moves a VMA without merging, then moves one beside another and expects a merge. The flag tests construct masks, set/clear/test combinations, compare legacy conversions, handle high-word flags when `NUM_VMA_FLAG_BITS > 64`, and verify count/diff/and helpers.

## Dependencies
The file depends on test harness allocation/linking helpers, assertion macros, `mk_vma_flags()`, and bitmap/flag primitives supplied by the VMA shim. Conditional high-bit coverage depends on the configured `NUM_VMA_FLAG_BITS`.

## Integration Points
This suite checks the flag helper layer that other VMA tests use before exercising merge or mmap behavior. It also guards compatibility with kernel code that still consumes a single-word `vm_flags_t`.

## Risks
Subtle risks are off-by-one errors in bitmap word loops, divergence between legacy and structured flags, empty-mask semantics, and high-bit behavior being untested when `NUM_VMA_FLAG_BITS <= 64`. Exact `memcmp()` comparisons require stable struct initialization.

## Test/Build Signals
Passing signals include no mismatches from `compare_legacy_flags()`, successful `copy_vma()` attachment/merge, and expected counts after flag clearing. Build failures usually indicate renamed flag bits, changed helper signatures, or VMA struct layout drift.
