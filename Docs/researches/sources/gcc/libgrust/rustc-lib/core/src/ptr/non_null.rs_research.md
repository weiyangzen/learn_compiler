# Research: sources/gcc/libgrust/rustc-lib/core/src/ptr/non_null.rs

## Purpose
This file defines `core::ptr::NonNull<T>`, a transparent wrapper around a non-null raw pointer with covariance over `T`. It exists to support low-level data structures and raw-pointer APIs that need a non-zero niche for layout optimization, especially `Option<NonNull<T>>`, while still exposing explicit unsafe boundaries for dereference and mutation.

## Important APIs/data structures
- `pub struct NonNull<T: ?Sized> { pointer: *const T }` stores a non-null pointer with `#[rustc_layout_scalar_valid_range_start(1)]` and `#[rustc_nonnull_optimization_guaranteed]`.
- Negative impls `!Send` and `!Sync` document that plain `NonNull` does not imply unique ownership.
- Constructors:
  - `dangling()` creates a well-aligned but potentially dangling sentinel pointer for sized `T`.
  - `new_unchecked(*mut T)` trusts the caller to provide non-null input.
  - `new(*mut T) -> Option<Self>` performs a null check.
- Pointer/ref conversion methods:
  - `as_ptr`, `cast<U>`, `as_ref`, `as_mut`
  - unstable `as_uninit_ref` and `as_uninit_mut` for `MaybeUninit<T>` access
- Slice-specific APIs on `NonNull<[T]>`:
  - `slice_from_raw_parts`, `len`, `as_non_null_ptr`, `as_mut_ptr`
  - `as_uninit_slice`, `as_uninit_slice_mut`
  - `get_unchecked_mut<I: SliceIndex<[T]>>`
- Trait impls wire the type into formatting, ordering, hashing, coercions, and conversions from `Unique<T>`, `&mut T`, and `&T`.

## Control flow
- Safe construction funnels through `new`, which branches on `ptr.is_null()` and returns `Some(new_unchecked(ptr))` or `None`.
- All dereference-style methods are tiny wrappers over raw-pointer casts and dereferences; the control flow is trivial, but each method shifts responsibility to the caller to uphold alignment, initialization, dereferenceability, and aliasing guarantees.
- Slice helpers build fat pointers from thin pointers plus length, then reuse slice-pointer methods such as `.len()` and `.get_unchecked_mut(index)`.
- Comparisons, hashing, and formatting delegate directly to the underlying raw pointer value rather than pointed-to data.

## Dependencies
- Uses `crate::mem::{self, MaybeUninit}` for alignment-derived dangling pointers and uninitialized access.
- Uses `crate::ptr::Unique` for conversion from unique ownership semantics into plain non-null semantics.
- Uses `crate::slice::{self, SliceIndex}` plus `super::slice_from_raw_parts_mut` to construct and index raw slice pointers.
- Uses `crate::ops::{CoerceUnsized, DispatchFromDyn}` and `crate::marker::Unsize` for DST coercions.
- Relies on `crate::cmp`, `fmt`, `hash`, and `convert::From` for standard trait integration.

## Integration points
- This type is a foundation for pointer-owning abstractions in `core` and `alloc`, especially where niche optimization matters.
- Conversion from `Unique<T>` makes it the less opinionated pointer form used after ownership/aliasing guarantees are no longer encoded by the wrapper itself.
- Slice-specific methods integrate with the `slice::index` machinery through `SliceIndex`, so unchecked raw slice element access follows the same indexing model as regular slice indexing.
- The `From<&T>` impl is a notable integration point with reference-based APIs, but the file explicitly warns that this does not authorize mutation unless an `UnsafeCell` is involved.

## Risks
- The major risk is misuse of `unsafe` dereference methods: non-null alone does not guarantee validity, initialization, provenance, or aliasing correctness.
- `dangling()` is not a "not initialized" sentinel because the address may coincidentally alias real memory.
- `From<&T>` can tempt callers into creating mutable raw access from shared references; the file calls out that mutating through such provenance is UB without `UnsafeCell`.
- Slice methods on `NonNull<[T]>` require single-allocation containment and `isize::MAX` size limits; violating those rules leads to UB even if returned pointers are unused.

## Test/build signals
- This file is heavily annotated with `#[stable]`, `#[unstable]`, and `#[rustc_const_*]` markers, indicating it is part of the standard-library surface and participates in feature-gated compiler testing.
- No local unit tests appear in the file; validation is likely via rustdoc examples, compiletest coverage for feature gates like `ptr_as_uninit`, `slice_ptr_get`, and `nonnull_slice_from_raw_parts`, plus downstream usage throughout pointer-owning containers.
