# Research: sources/linux/include/linux/bsearch.h

## Purpose
Provides the kernel binary-search interface for sorted arrays and an inline implementation usable by headers and hot call sites.

## Important APIs/Data Structures
The public API is `bsearch(const void *key, const void *base, size_t num, size_t size, cmp_func_t cmp)`. The inline helper `__inline_bsearch()` performs the same logic using a comparison callback from `linux/types.h`.

## Control Flow
The helper loops while `num > 0`, selects the middle element as `pivot`, calls `cmp(key, pivot)`, returns on equality, narrows to the upper half for positive comparisons, and otherwise narrows to the lower half by halving `num`.

## Dependencies
Includes `linux/types.h` for `size_t` and `cmp_func_t`.

## Integration Points
Used by kernel subsystems that maintain sorted in-memory arrays, including BTF ID set lookups in this work item.

## Risks
The array must be sorted according to the same comparator, and `size` must match the element layout. The pointer arithmetic assumes byte-wise addressing through `const char *pivot`.

## Test/Build Signals
Build failures catch missing comparator types. Behavioral tests should cover empty arrays, first/last elements, not-found paths, duplicate-key expectations, and comparator ordering.
