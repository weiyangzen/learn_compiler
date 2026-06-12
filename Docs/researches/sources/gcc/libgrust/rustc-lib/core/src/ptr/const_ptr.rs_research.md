# Research: sources/gcc/libgrust/rustc-lib/core/src/ptr/const_ptr.rs

## Purpose
`ptr/const_ptr.rs` implements inherent methods and trait impls for raw immutable pointers, `*const T`, and raw slice pointers, `*const [T]`. It is the user-facing method layer on top of the lower-level primitives defined in `ptr/mod.rs`.

## Important APIs/data structures
- `#[lang = "const_ptr"] impl<T: ?Sized> *const T` provides:
  - nullness/casting: `is_null`, `cast`
  - reference views: `as_ref`, unstable `as_uninit_ref`
  - pointer arithmetic: `offset`, `wrapping_offset`, `offset_from`, `add`, `sub`, `wrapping_add`, `wrapping_sub`
  - comparison helpers: unstable `guaranteed_eq`, `guaranteed_ne`
  - fat-pointer manipulation: unstable `set_ptr_value`
  - memory operations: `read`, `read_volatile`, `read_unaligned`, `copy_to`, `copy_to_nonoverlapping`
  - alignment helper: `align_offset`
- `#[lang = "const_slice_ptr"] impl<T> *const [T]` provides `len`, `as_ptr`, `get_unchecked`, and unstable `as_uninit_slice`.
- Trait impls cover `PartialEq`, `Eq`, `Ord`, and `PartialOrd` for raw const pointers.

## Control flow
- Most methods are thin wrappers over intrinsics or `ptr/mod.rs` free functions, preserving one canonical implementation of the unsafe operation.
- Null-handling methods branch early and produce `Option<&T>`/`Option<&MaybeUninit<T>>`.
- Arithmetic helpers distinguish strict provenance-preserving operations (`offset`, `add`, `sub`) from wrapping variants that defer UB until dereference.
- `offset_from` asserts that `T` is not zero-sized and then delegates to `intrinsics::ptr_offset_from`.
- Raw slice methods recover metadata like length without dereferencing, using the shared fat-pointer representation from `ptr/mod.rs`.

## Dependencies
- Imports `super::*`, so it depends heavily on `ptr/mod.rs` free functions, shared structs (`Repr`, `FatPtr`), and re-exported intrinsics.
- Uses `crate::intrinsics`, `crate::mem`, and `crate::slice::{self, SliceIndex}`.
- Uninitialized reference APIs rely on `MaybeUninit<T>`.

## Integration points
- Serves as the method surface that forwards into `ptr/mod.rs` operations like `read`, `copy_nonoverlapping`, and `align_offset`.
- Complements `mut_ptr.rs`; many APIs exist in immutable and mutable mirror form.
- Raw slice helpers integrate with `slice::from_raw_parts` and indexing through `SliceIndex`.
- Const-evaluable pointer comparisons and arithmetic expose compiler intrinsics to user code with carefully constrained semantics.

## Risks
- The file is dense with unsafe preconditions around alignment, provenance, initialization, and aliasing. Violating them typically produces UB, not recoverable errors.
- `guaranteed_eq`/`guaranteed_ne` are explicitly not soundness primitives; using them for correctness would be a design bug.
- `set_ptr_value` manipulates fat-pointer internals and therefore depends on layout assumptions intentionally confined to `core`.
- Slice-pointer helpers require the entire region to live inside a single allocation, even for zero-length slices.

## Test/build signals
- The file contains many rustdoc examples documenting valid and invalid patterns, including fat-pointer and slice-pointer behavior.
- Lang-item and const-stability annotations show these methods are part of the compiler and stdlib pointer contract.
- No inline unit tests appear here; the primary verification signals are documentation examples and heavy reuse by pointer APIs elsewhere.
