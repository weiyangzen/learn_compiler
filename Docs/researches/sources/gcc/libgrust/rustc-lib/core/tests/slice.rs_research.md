# Research: sources/gcc/libgrust/rustc-lib/core/tests/slice.rs

## Purpose
Provides an extensive conformance and regression suite for slice APIs, spanning search, partitioning, iterator semantics, chunk/window iterators, indexing, rotation, sorting and selection, alignment transforms, deduplication, in-place copying, sortedness checks, and destructor behavior.

## Important APIs/data structures
- Search/order APIs: `position`, `rposition`, `binary_search`, `partition_point`, `find`, `rfind`
- Iterator families: `iter`, `iter_mut`, `chunks`, `chunks_mut`, `chunks_exact`, `array_chunks`, `array_windows`, `rchunks`, `windows`, and exact/mutable variants
- Indexing APIs tested through the `slice_index` module, including `index`, `get`, `get_mut`, and unchecked variants
- Mutation/order APIs: `rotate_left`, `rotate_right`, `sort_unstable`, `select_nth_unstable`, `copy_within`
- Layout APIs: `align_to`, `align_to_mut`
- Dedup and ordering APIs: `partition_dedup[_by]`, `is_sorted`, `is_sorted_by_key`
- Test support from `rand` and `core::slice::heapsort`

## Control flow
The file is structured as a long sequence of focused test groups. Early sections validate basic search and iterator counting for many chunk/window families. Mid-file, `test_iter_ref_consistency` checks pointer identity across iterator methods, and the nested `slice_index` module systematically cross-checks all indexing entry points for equivalent ranges and panic cases. Later sections move into rotations, randomized unstable sorting and nth-selection, alignment reinterpretation, partition/dedup behavior, bounded `copy_within` mutation including panic diagnostics, sortedness predicates, and destructor execution for slice literals. Several sections use loops or randomized rounds to broaden coverage beyond hand-picked inputs.

## Dependencies
- Depends on `core` slice APIs and on `rand` for randomized sorting/selection tests.
- Uses `Cell`, custom structs with `Drop`, `Vec`, and `StdRng`.
- Some tests are gated for `miri` or `wasm32` due to cost or platform limitations.

## Integration points
- This file is effectively the behavioral specification suite for a large fraction of slice functionality in `core`.
- It integrates with iterator traits, indexing traits, sorting internals, memory-layout reinterpretation, and panic message contracts.

## Risks
- Very broad scope means internal changes to slice algorithms can trigger many unrelated-looking failures.
- Some tests intentionally lock in implementation details, such as duplicate-location behavior in `binary_search` and panic text for `copy_within`.
- Randomized tests improve coverage but can complicate debugging when a low-level algorithm regresses.
- Unsafe layout tests (`align_to`) rely on carefully constructed harnesses to stay sound.

## Test/build signals
- Strongest signal file in this subset by volume and breadth.
- Includes compile-time, runtime, randomized, panic, and brute-force coverage across many slice subsystems.
