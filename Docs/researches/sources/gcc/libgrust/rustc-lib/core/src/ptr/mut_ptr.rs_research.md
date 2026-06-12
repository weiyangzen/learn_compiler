# Research: sources/gcc/libgrust/rustc-lib/core/src/ptr/mut_ptr.rs

## Purpose
`ptr/mut_ptr.rs` implements inherent methods and trait impls for raw mutable pointers, `*mut T`, and raw mutable slice pointers, `*mut [T]`. It mirrors `const_ptr.rs` but adds unique-reference creation and mutating memory operations.

## Important APIs/data structures
- `#[lang = "mut_ptr"] impl<T: ?Sized> *mut T` provides:
  - nullness/casting: `is_null`, `cast`
  - shared/mutable reference views: `as_ref`, `as_mut`
  - uninitialized views: unstable `as_uninit_ref`, `as_uninit_mut`
  - arithmetic: `offset`, `wrapping_offset`, `offset_from`, `add`, `sub`, `wrapping_add`, `wrapping_sub`
  - comparison helpers: unstable `guaranteed_eq`, `guaranteed_ne`
  - fat-pointer mutation: unstable `set_ptr_value`
  - memory operations: `read`, `read_volatile`, `read_unaligned`, `copy_to`, `copy_to_nonoverlapping`, `copy_from`, `copy_from_nonoverlapping`, `drop_in_place`, `write`, `write_bytes`, `write_volatile`, `write_unaligned`, `replace`, `swap`
  - alignment helper: `align_offset`
- `#[lang = "mut_slice_ptr"] impl<T> *mut [T]` provides `len`, `as_mut_ptr`, `get_unchecked_mut`, unstable `as_uninit_slice`, and unstable `as_uninit_slice_mut`.
- Trait impls cover `PartialEq`, `Eq`, `Ord`, and `PartialOrd` for raw mutable pointers.

## Control flow
- Like `const_ptr.rs`, most methods are wrappers that delegate to the canonical `ptr/mod.rs` free functions.
- Nullable-to-reference methods branch on `is_null()` and then form either shared or unique references, with aliasing rules tightened for mutable outputs.
- Copy helpers deliberately expose both argument orders:
  - `copy_to*` keeps the same order as free `ptr::copy*`
  - `copy_from*` reverses source/destination for method ergonomics
- Mutation helpers (`write`, `replace`, `swap`, `drop_in_place`) forward directly into low-level primitives rather than reimplementing semantics.
- Raw mutable slice helpers reconstruct slice lengths from fat-pointer metadata and then form `MaybeUninit` slices when requested.

## Dependencies
- Imports `super::*`, so it depends on `ptr/mod.rs` for shared operations and representations.
- Uses `crate::intrinsics` and `crate::slice::{self, SliceIndex}`.
- Relies on `MaybeUninit<T>` from surrounding `ptr` imports via `super::*`.

## Integration points
- Forms the mutable mirror to `const_ptr.rs`; together they make the inherent-method API on raw pointers feel symmetric.
- Mutable reference and mutable slice conversions are a key bridge from raw-pointer code back into borrowed Rust APIs when invariants can be justified.
- All writing/dropping methods route into `ptr/mod.rs`, centralizing actual semantics and keeping this file as the method adapter layer.

## Risks
- Mutable conversions (`as_mut`, `as_uninit_mut`, `as_uninit_slice_mut`) have stricter aliasing requirements than shared conversions; violating them is an easy soundness bug in unsafe code.
- The method surface is broad and convenient, which can obscure that every interesting operation still inherits the same strict pointer validity and provenance constraints.
- `guaranteed_ne` is marked `unsafe` here and, like its const counterpart, is not suitable as a correctness oracle.
- Mutable raw slice formation requires single-allocation containment and correct total byte size, which is easy to violate in hand-written pointer arithmetic.

## Test/build signals
- The file includes many rustdoc examples for pointer arithmetic, mutation, copying, and slice-pointer access.
- Lang-item annotations (`mut_ptr`, `mut_slice_ptr`) indicate compiler-level integration.
- No inline unit tests are present; validation signals come from documentation coverage and reuse of shared low-level implementations in `ptr/mod.rs`.
