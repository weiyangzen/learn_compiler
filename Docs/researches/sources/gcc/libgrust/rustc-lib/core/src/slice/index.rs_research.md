# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/index.rs

## Purpose
This file defines the indexing model for slices, including the `SliceIndex` unsafe trait and its implementations for `usize` and all supported range types. It centralizes safe checked access, unchecked raw-pointer access, and panic behavior for slice indexing.

## Important APIs/data structures
- Public trait impls:
  - `ops::Index<I> for [T]`
  - `ops::IndexMut<I> for [T]`
- Panic helpers:
  - `slice_start_index_len_fail`
  - `slice_end_index_len_fail`
  - `slice_index_order_fail`
  - `slice_start_index_overflow_fail`
  - `slice_end_index_overflow_fail`
- Sealing module:
  - `private_slice_index::Sealed` restricts external `SliceIndex` impls to standard index types
- `pub unsafe trait SliceIndex<T: ?Sized>` with methods:
  - `get`, `get_mut`
  - `get_unchecked`, `get_unchecked_mut`
  - `index`, `index_mut`
- Implementations exist for:
  - `usize`
  - `Range<usize>`
  - `RangeTo<usize>`
  - `RangeFrom<usize>`
  - `RangeFull`
  - `RangeInclusive<usize>`
  - `RangeToInclusive<usize>`

## Control flow
- `Index` and `IndexMut` simply delegate to the chosen `SliceIndex` impl.
- Checked APIs (`get`, `get_mut`) branch on range validity and bounds, returning `None` instead of panicking.
- Panicking APIs (`index`, `index_mut`) perform ordered checks and route failures to dedicated cold panic functions for better code generation and caller diagnostics.
- Unchecked APIs build element or subslice raw pointers directly from the underlying slice pointer once the caller promises correctness.
- Range-based impls often normalize themselves by delegating to `Range<usize>` logic, reducing duplication.
- Inclusive-range impls guard against `usize::MAX` overflow before converting to half-open ranges.

## Dependencies
- Uses `crate::ops` for indexing traits and range types.
- Uses `crate::ptr` for `slice_from_raw_parts` and `slice_from_raw_parts_mut`.
- Depends on slice raw-pointer methods such as `as_ptr`, `as_mut_ptr`, and pointer arithmetic.

## Integration points
- This trait is the shared machinery behind `slice[idx]`, `slice.get(idx)`, and internal raw slice indexing in other modules such as `ptr::NonNull<[T]>`.
- The `#[rustc_on_unimplemented]` annotation feeds better compiler diagnostics, especially for string indexing misuse.
- The sealing pattern keeps index semantics coherent across the standard library by preventing downstream crates from inventing incompatible `SliceIndex` impls.

## Risks
- `SliceIndex` is `unsafe` because its unchecked methods must preserve reference validity if called with a valid slice; unsound impls would compromise all slice indexing.
- Pointer arithmetic relies on `isize::MAX` and in-bounds guarantees; violating them is UB even if the returned pointer is never dereferenced.
- Inclusive range conversion around `usize::MAX` is a notable edge case handled explicitly; regressions there would surface as overflow bugs or miscompiled indexing.

## Test/build signals
- The file uses stable API markers for longstanding indexing behavior and unstable markers for direct `SliceIndex` methods, indicating layered test coverage.
- Cold `#[track_caller]` panic helpers suggest diagnostics are part of the intended contract and likely asserted in tests.
- No local unit tests appear here, but this file underpins nearly every slice indexing operation and therefore has broad indirect coverage.
