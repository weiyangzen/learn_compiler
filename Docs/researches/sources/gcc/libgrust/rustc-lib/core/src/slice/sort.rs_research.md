# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/sort.rs

## Purpose

This file contains the internal unstable-sorting and selection machinery for slices. Its main implementation is pattern-defeating quicksort (pdqsort-inspired), with heapsort fallback for worst-case guarantees and a quickselect-style path for `select_nth_unstable`.

## Important APIs and Data Structures

- Core helper struct:
  - `CopyOnDrop<T> { src: *mut T, dest: *mut T }`
  - on drop, it copies one element back into place, providing panic-safety for temporarily moved pivots or insertion-sort holes
- Sorting primitives:
  - `shift_head`, `shift_tail`
  - `partial_insertion_sort`
  - `insertion_sort`
  - `pub fn heapsort`
- Partition/pivot logic:
  - `partition_in_blocks`
  - `partition`
  - `partition_equal`
  - `break_patterns`
  - `choose_pivot`
- Recursion/entry points:
  - `recurse`
  - `pub fn quicksort`
  - `partition_at_index_loop`
  - `pub fn partition_at_index`

## Control Flow

- Small local-order repair:
  - `shift_head` and `shift_tail` implement insertion-sort style hole-shifting with panic-safe temporary storage.
  - `partial_insertion_sort` scans for a bounded number of adjacent inversions and tries to repair nearly sorted slices in linear time.
  - `insertion_sort` is used on short slices.
- Heapsort fallback:
  - `heapsort` builds a max-heap in place and repeatedly extracts the maximum.
  - It is marked unstable and cold because it serves primarily as the worst-case guardrail.
- Partitioning:
  - `partition_in_blocks` performs block-oriented partitioning to reduce branch cost.
  - `partition` moves the pivot to the front, scans inward for out-of-order pairs, then delegates the interior region to `partition_in_blocks`.
  - `partition_equal` is a special-case partition used when many duplicates are expected.
- Pivot handling:
  - `choose_pivot` uses median-of-three for shorter slices and a median-of-medians neighborhood strategy for larger ones.
  - If too many swaps are required during pivot selection, it treats the data as likely descending and reverses the slice.
  - `break_patterns` pseudo-randomly swaps a few central-area candidates to avoid repeated bad partitions.
- Main quicksort recursion:
  - `quicksort` ignores zero-sized types, computes a bad-partition limit proportional to `log2(len)`, then calls `recurse`.
  - `recurse` loops rather than blindly recursing on both sides:
    - insertion sort for very short slices
    - heapsort when the bad-partition limit is exhausted
    - optional pattern breaking after imbalanced partitions
    - optional partial insertion sort when the data looks already sorted
    - duplicate-aware `partition_equal` when the predecessor equals the chosen pivot
    - normal `partition` otherwise
    - recurse only into the shorter side, then tail-continue on the longer side to cap stack growth
- Selection:
  - `partition_at_index_loop` reuses the same pivot and duplicate-handling strategy to narrow onto a target index.
  - `partition_at_index` handles fast edge cases for `index == 0` and `index == len - 1`, then uses the loop for the general case and finally returns `(left, pivot, right)`.

## Dependencies

- `crate::cmp` for ordering and min/max decisions
- `crate::mem::{self, MaybeUninit, ManuallyDrop}` for temporary storage and panic-safe moved values
- `crate::ptr` for unchecked swaps, reads, writes, copies, and pointer arithmetic
- The algorithms are consumed from `slice/mod.rs`, not exposed as a standalone public module except for unstable `heapsort`

## Integration Points

- `slice/mod.rs` wires public APIs into this file:
  - `sort_unstable`, `sort_unstable_by`, `sort_unstable_by_key` call `quicksort`
  - `select_nth_unstable*` call `partition_at_index`
  - unstable `heapsort` is re-exported for internal/unit-test purposes
- Comparators are passed as `FnMut(&T, &T) -> bool`, so public `Ordering`-based APIs are adapted into a “strict less-than” closure before arriving here.
- The file is allocator-free and core-compatible, which is why it implements unstable in-place sort rather than stable buffered sort.

## Risks

- This module is dense with unsafe pointer manipulation and panic-safety machinery. `CopyOnDrop` correctness is central: a missed guard path can leak moved values or duplicate drops.
- Correctness depends on the comparator defining a total order. `slice/mod.rs` documents this for callers, but this file assumes it.
- Partition behavior around duplicates is subtle. The predecessor-based `partition_equal` fast path is key to avoiding pathological duplicate-heavy recursion.
- Performance and worst-case guarantees depend on several heuristics:
  - insertion-sort threshold
  - partial insertion limit
  - block size
  - pivot strategy thresholds
  - bad-partition limit
  Changes here may preserve correctness while significantly shifting runtime behavior.
- Zero-sized types are intentionally treated as a no-op for sort/select; callers relying on side effects in comparators should not expect them to run.

## Test/Build Signals

- File header explicitly cites the pdqsort origin and states the design goal: unstable, no-allocation sorting compatible with `libcore`.
- The unstable public re-export of `heapsort` in `slice/mod.rs` exists specifically because there is otherwise no direct path to unit test it; that is a strong signal about intended internal verification.
- Safety comments are extensive around unchecked indexing and pointer copies, indicating the implementation has been structured for manual invariant review in addition to automated tests.
- Public slice methods that depend on this file carry long doc examples in `slice/mod.rs`, so doctests and slice API tests indirectly exercise these internals.
