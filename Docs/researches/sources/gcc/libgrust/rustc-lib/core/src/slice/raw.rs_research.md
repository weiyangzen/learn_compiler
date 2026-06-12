# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/raw.rs

## Purpose

This file provides the low-level constructors that turn raw pointers or single references into slice references. It is the narrow unsafe bridge between pointer-based memory and Rust slice references.

## Important APIs and Data Structures

- `pub unsafe fn from_raw_parts<'a, T>(data: *const T, len: usize) -> &'a [T]`
- `pub unsafe fn from_raw_parts_mut<'a, T>(data: *mut T, len: usize) -> &'a mut [T]`
- `pub fn from_ref<T>(s: &T) -> &[T]`
- `pub fn from_mut<T>(s: &mut T) -> &mut [T]`
- No custom structs are introduced here; the main “data structure” is the slice fat pointer produced through `ptr::slice_from_raw_parts` / `ptr::slice_from_raw_parts_mut`.

## Control Flow

- `from_raw_parts` and `from_raw_parts_mut` follow the same pattern:
  - assert in debug builds that the pointer is aligned and non-null using `intrinsics::is_aligned_and_not_null`
  - assert in debug builds that `size_of::<T>() * len <= isize::MAX`
  - construct a raw slice pointer with `ptr::slice_from_raw_parts*`
  - dereference that raw slice pointer into a reference
- `from_ref` and `from_mut` are safe adapters that delegate directly to `crate::array::{from_ref, from_mut}` to produce length-1 slices without copying.

## Dependencies

- `crate::intrinsics::is_aligned_and_not_null` for debug-only contract checking
- `crate::mem` for size calculations
- `crate::ptr` for raw slice pointer construction
- `crate::array` for safe single-element conversion helpers

## Integration Points

- These functions are re-exported by `slice/mod.rs` and back several stable APIs visible as `core::slice::from_raw_parts`, `from_raw_parts_mut`, `from_ref`, and `from_mut`.
- `slice/mod.rs` also uses these constructors internally in `align_to` and `align_to_mut` after computing aligned subregions.
- Because these APIs create references, they connect raw allocation/pointer code to the borrow-checked slice world; any misuse becomes undefined behavior in all downstream slice consumers.

## Risks

- The safety contract is strict and cannot be enforced by the implementation itself:
  - pointer must be valid for the entire region
  - memory must belong to a single allocation
  - data must be initialized for `T`
  - aliasing rules for shared vs mutable references must hold
  - even zero-length slices require non-null aligned pointers
- The functions only use `debug_assert!`, so release builds rely entirely on caller correctness.
- The returned lifetime is inferred from use site, so accidental overextension of lifetime is a common API misuse risk if callers do not tie it to an owning value.

## Test/Build Signals

- The file contains detailed safety docs and positive/negative examples, including a concrete unsound “join contiguous slices from separate allocations” example. That is a strong documentation-driven validation signal.
- Both pointer constructors are `#[stable(feature = "rust1", since = "1.0.0")]`, indicating very old, foundational APIs with strong compatibility expectations.
- `from_ref` / `from_mut` are stable since 1.28.0 and routed through `array` helpers, which suggests the preferred implementation path is shared rather than duplicated here.
