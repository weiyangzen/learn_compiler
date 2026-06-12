# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/mod.rs

## Purpose

This file is the top-level implementation surface for Rust core slices. It defines the `impl<T> [T]` methods that expose indexing, splitting, iteration, search, sorting, rotation, copying, alignment, and ordering helpers for slices, and it re-exports the slice submodules that provide iterator types, raw constructors, indexing traits, and sort internals.

## Important APIs and Data Structures

- `#[lang = "slice"] impl<T> [T]` is the central data-model hook. The file provides methods directly on the built-in slice type rather than wrapping it in a library struct.
- Re-export surface:
  - iterator types from `iter` such as `Iter`, `IterMut`, `Chunks`, `Windows`, `Split*`, `RChunks*`, `ArrayChunks*`, and `ArrayWindows`
  - raw constructors from `raw`: `from_raw_parts`, `from_raw_parts_mut`, `from_ref`, `from_mut`
  - `SliceIndex` from `index`
  - unstable `heapsort` from `sort`
- Important public method groups in this file:
  - shape/access: `len`, `is_empty`, `first`, `last`, `get`, `get_mut`, `get_unchecked`, `get_unchecked_mut`
  - iteration/views: `iter`, `iter_mut`, `windows`, `chunks*`, `rchunks*`, `array_chunks*`, `array_windows`
  - splitting: `split_at`, `split_at_mut`, `split*`, `rsplit*`, `splitn*`
  - search/order: `contains`, `starts_with`, `ends_with`, `binary_search*`, `is_sorted*`, `partition_point`
  - mutation/permutation: `swap`, `reverse`, `rotate_left`, `rotate_right`, `fill`, `clone_from_slice`, `copy_from_slice`, `copy_within`, `swap_with_slice`
  - selection/dedup: `sort_unstable*`, `select_nth_unstable*`, `partition_dedup*`
  - layout reinterpretation: `align_to_offsets`, `align_to`, `align_to_mut`

## Control Flow

- The file starts as a facade module: it imports core primitives, declares submodules, and re-exports the public iterator/raw/index/sort entry points.
- `impl<T> [T]` methods split into two broad styles:
  - direct pattern-match or pointer/length methods for simple accessors such as `first`, `split_first`, `last`, and `len`
  - wrapper methods that delegate to specialized submodules for complex behavior:
    - `sort_unstable*` call `sort::quicksort`
    - `select_nth_unstable*` call `sort::partition_at_index`
    - `rotate_left` and `rotate_right` call `rotate::ptr_rotate`
    - raw reinterpretation methods call `raw::from_raw_parts*`
- Search/control-heavy methods use hand-written loops with unchecked indexing after establishing invariants. Examples:
  - `binary_search_by` maintains `base` and `size` and uses one final comparison to return either `Ok(index)` or insertion position `Err(index)`
  - `partition_point` performs a binary-search-style predicate boundary search
  - `partition_dedup_by` uses raw pointers plus `next_read`/`next_write` cursors to compact unique consecutive elements to the front
- Alignment handling is split between:
  - `align_to_offsets`, which computes the reinterpretation chunk sizes using a local `gcd` helper over type sizes
  - `align_to` / `align_to_mut`, which find an aligned split point and then build prefix/middle/suffix slices through raw constructors

## Dependencies

- Internal slice modules:
  - `iter` for iterator structs and traversal behavior
  - `raw` for reference/pointer-to-slice construction
  - `rotate` for in-place rotation algorithm
  - `sort` for pdqsort/heapsort/selection internals
  - `index` for `SliceIndex`
  - `cmp`, `ascii`, `memchr` for auxiliary behaviors exposed elsewhere in the slice API
- Core crates/modules used directly:
  - `crate::ptr` and `crate::mem` for unchecked access, copying, swapping, and layout work
  - `crate::cmp::Ordering` for binary search and sortedness APIs
  - `crate::ops::{Range, RangeBounds}` for `copy_within` and slicing helpers
  - `crate::num::NonZeroUsize` appears in the module imports and supports APIs elsewhere in the file

## Integration Points

- This file is the canonical core implementation behind most `&[T]` and `&mut [T]` methods used throughout the standard library and any Rust code compiled against core.
- It bridges high-level slice methods to lower-level algorithm files:
  - `slice/mod.rs` is the stable user-facing surface
  - `slice/raw.rs`, `slice/rotate.rs`, and `slice/sort.rs` provide the unsafe/internal engines
- The `#[lang = "slice"]` attribute means compiler and library infrastructure treat this impl as the fundamental slice method definition site.
- The exported `SliceIndex` trait integrates indexing expressions and safe/unsafe accessors with the rest of the language and library.

## Risks

- Many methods rely on unsafe unchecked indexing or pointer arithmetic after proving invariants locally. Maintenance risk is concentrated in keeping those invariants synchronized with future edits.
- `sort_unstable*`, `select_nth_unstable*`, and rotation are thin wrappers over internal algorithms; regressions in the submodules surface here as stable slice API bugs.
- `align_to` and `align_to_mut` are effectively typed transmutes over a middle region. Misuse is caller-unsafe and can violate alignment or representation assumptions for `U`.
- `partition_dedup_by` deliberately mutates in-place while tolerating possible panics from the user callback. The code is structured to keep the slice valid at every step, but that guarantee depends on careful pointer discipline.
- Several methods panic on shape mismatches or bounds errors (`copy_from_slice`, `copy_within`, `rotate_*`, selection APIs). Callers must enforce preconditions.

## Test/Build Signals

- Extensive doc comments with runnable examples indicate the file is expected to participate in Rust doctest-style validation.
- Stability attributes show a mix of mature stable APIs and actively gated unstable features such as `array_chunks`, `array_windows`, `slice_partition_dedup`, `is_sorted`, and `partition_point`.
- `#[cfg(not(test))]` on the main slice impl indicates test builds may use alternate arrangements, which matters when mapping behavior from source to test configuration.
- Multiple inline safety comments document intended invariants around unchecked access and raw-pointer operations; these are strong maintenance signals even where no explicit tests are visible in this file.
