# Research: sources/linux/drivers/md/dm-vdo/indexer/radix-sort.c

## Purpose

This file implements a reusable in-place American Flag radix sorter for arrays of pointers to fixed-length byte keys. It provides an unstable 8-bit radix exchange sort with insertion-sort fallback for small piles.

## Important APIs/Data Structures

Public APIs are `uds_make_radix_sorter`, `uds_free_radix_sorter`, and `uds_radix_sort`. Private structures include `histogram`, `task`, and `radix_sorter`. Constants include `INSERTION_SORT_THRESHOLD` and 256 byte bins. The sorter stores reusable bin counts, pile pointers, a manually managed task stack, and a fixed insertion-task list.

## Control Flow

`uds_make_radix_sorter` sizes the task stack from the maximum supported count. `uds_radix_sort` handles empty or zero-length input as sorted, uses insertion sort for tiny arrays, rejects counts above the sorter capacity, then repeatedly processes tasks. Each task measures byte histograms at the current offset, computes pile boundaries, pushes large piles to the stack and small piles to an insertion list, permutes keys into bins in place, clears histogram state, and insertion-sorts small piles.

## Dependencies

It depends on Linux integer limits/types, VDO allocation, string helpers, and UDS error constants surfaced through included headers.

## Integration Points

The sorter is a general helper for indexer components that need deterministic ordering of fixed-size byte keys, likely chapter/delta index construction paths outside this group. It does not depend on storage or session state.

## Risks

The implementation relies on careful invariants that histogram fields and sizes are zeroed as piles are consumed. It is unstable, so callers must not depend on preserving order among equal keys. The task stack sizing is approximate and returns `UDS_BAD_STATE` if exceeded. In-place pointer permutation is sensitive to off-by-one errors around `last_key`, `pile`, and `fence`.

## Test/Build Signals

Useful tests include empty input, zero-length keys, small insertion-sort inputs, duplicate keys, long common prefixes, maximum configured count, count greater than capacity, and randomized comparisons against a stable reference sorted by `memcmp`. Build signals include pointer constness warnings in `uds_radix_sort`.
