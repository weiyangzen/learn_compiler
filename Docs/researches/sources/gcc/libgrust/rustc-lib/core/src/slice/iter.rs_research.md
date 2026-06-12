# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/iter.rs

## Purpose
This file implements the slice iterator family for shared, mutable, splitting, windowing, chunking, and array-based traversal patterns. It is the core execution engine behind most `&[T]` and `&mut [T]` iterator-producing APIs in `core`.

## Important APIs/data structures
- Base iterators:
  - `Iter<'a, T>` and `IterMut<'a, T>`
  - `IntoIterator` impls for `&[T]` and `&mut [T]`
- Splitting iterators:
  - `Split`, `SplitInclusive`, `SplitMut`, `SplitInclusiveMut`
  - `RSplit`, `RSplitMut`
  - `SplitN`, `RSplitN`, `SplitNMut`, `RSplitNMut`
  - helper trait `SplitIter` and internal adapter `GenericSplitN<I>`
- Window/chunk iterators:
  - `Windows`
  - `Chunks`, `ChunksMut`
  - `ChunksExact`, `ChunksExactMut`
  - `RChunks`, `RChunksMut`
  - `RChunksExact`, `RChunksExactMut`
- Const-generic array iterators:
  - `ArrayWindows<'a, T, const N: usize>`
  - `ArrayChunks<'a, T, const N: usize>`
  - `ArrayChunksMut<'a, T, const N: usize>`
- Trait integrations:
  - `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`
  - `TrustedLen` and `TrustedRandomAccess` for optimizer/internal iterator consumers

## Control flow
- `Iter`/`IterMut` maintain a start pointer plus end pointer; iteration advances from either side via macro-generated logic. Zero-sized types use a special encoding where `end` represents length rather than a true address.
- Splitting iterators repeatedly search for predicate matches using `position`/`rposition`, then carve the current slice into head/tail segments and update the stored remainder.
- Mutable splitting/chunking variants use `mem::replace(&mut self.v, &mut [])` plus `split_at_mut` to move the borrow out temporarily and avoid aliasing violations.
- `SplitInclusive` variants include the matched separator in the yielded chunk by adjusting the split index by one.
- `GenericSplitN` wraps a split iterator and decrements a counter; when only one split remains it returns the remainder through `finish()`.
- `Windows` slides by one element at a time; `Chunks` and `RChunks` advance in non-overlapping groups from front or back; `Exact` variants precompute and retain a remainder that is never yielded by iteration.
- Array-based iterators either use raw pointers plus a remaining-window count (`ArrayWindows`) or reinterpret slices as `&[[T; N]]` / `&mut [[T; N]]` and delegate to `Iter`/`IterMut` (`ArrayChunks`, `ArrayChunksMut`).
- Many iterators implement `__iterator_get_unchecked` and `TrustedRandomAccess` to support optimized indexed iteration by compiler/runtime internals.

## Dependencies
- Imports sibling macro module `slice/iter/macros.rs`.
- Uses `crate::cmp`, `fmt`, `mem`, `num::NonZeroUsize`, and `ptr::NonNull`.
- Uses `crate::intrinsics::{assume, exact_div, unchecked_sub}` indirectly via base iterator macros.
- Uses `crate::iter::{FusedIterator, TrustedLen, TrustedRandomAccess}` for trait-level optimization hooks.
- Uses sibling helpers `from_raw_parts` and `from_raw_parts_mut` to reconstruct slices from raw pointers.

## Integration points
- This file backs nearly every high-level slice traversal API exposed on `[T]`, including `iter`, `iter_mut`, `split*`, `windows`, `chunks*`, `rchunks*`, `array_windows`, and `array_chunks*`.
- It relies on the macro file to share low-level iteration code between immutable and mutable base iterators.
- `TrustedLen` and `TrustedRandomAccess` make these iterators important to downstream optimizations in collection, zip, and specialization-heavy iterator pipelines.
- Const-generic iterators integrate newer array-view APIs into the same slice-iterator infrastructure.

## Risks
- Unsafe pointer manipulation is pervasive in the base iterators and random-access hooks; bugs here would affect broad swaths of the standard library.
- Zero-sized type handling is subtle: iterator emptiness, length computation, and pointer updates all diverge from non-ZST behavior.
- Mutable iterators must avoid aliasing while repeatedly splitting and yielding `&mut` subslices; the `mem::replace` pattern is correct but easy to regress.
- Many iterators assume nonzero chunk/window sizes are enforced by constructors elsewhere; misuse at call sites could cause divide-by-zero or logic errors if invariants changed upstream.
- Feature-gated iterators like `split_inclusive`, `array_windows`, and `array_chunks` are still evolving and likely have less historical hardening than the stable base iterators.

## Test/build signals
- The file mixes long-stable iterators with unstable feature-gated ones, suggesting a combination of regression tests, compiletests, and rustdoc examples.
- Widespread `TrustedLen`/`TrustedRandomAccess` impls signal optimizer-facing contracts that are sensitive to correctness and likely covered by iterator semantics and codegen tests.
- No inline test module is present, but the scope of this file means it is indirectly exercised by a large portion of the standard library.
