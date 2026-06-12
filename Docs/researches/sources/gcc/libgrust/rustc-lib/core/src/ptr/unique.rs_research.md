# Research: sources/gcc/libgrust/rustc-lib/core/src/ptr/unique.rs

## Purpose
This file defines the unstable internal `Unique<T>` pointer wrapper. It represents a non-null raw pointer that semantically owns and uniquely aliases its referent, giving library internals a way to encode stronger ownership assumptions than `NonNull<T>`.

## Important APIs/data structures
- `pub struct Unique<T: ?Sized>` stores:
  - `pointer: *const T`
  - `_marker: PhantomData<T>` so drop checking treats the wrapper as logically owning `T`
- Unsafe auto-trait impls:
  - `Send` if `T: Send`
  - `Sync` if `T: Sync`
  These are justified by the intended unaliased ownership semantics, not by compiler-enforced guarantees.
- Core methods:
  - `dangling()` for well-aligned non-null initialization
  - `new_unchecked`, `new`
  - `as_ptr`, `as_ref`, `as_mut`, `cast`
- Trait impls:
  - `Clone`, `Copy`
  - `CoerceUnsized`, `DispatchFromDyn`
  - `fmt::Debug`, `fmt::Pointer`
  - `From<&mut T>`

## Control flow
- Construction mirrors `NonNull`: `new` branches on nullness, while `new_unchecked` simply wraps the pointer.
- `dangling` computes an alignment-based address and delegates to `new_unchecked`.
- Dereference methods are thin unsafe wrappers over `self.as_ptr()`.
- `cast` preserves the non-null invariant while changing pointee type.
- There is no runtime enforcement of unique aliasing; control flow is minimal because the abstraction relies almost entirely on caller discipline and higher-level container invariants.

## Dependencies
- Uses `crate::marker::{PhantomData, Unsize}` to represent ownership and enable DST coercions.
- Uses `crate::ops::{CoerceUnsized, DispatchFromDyn}` for coercion behavior.
- Uses `crate::mem` for alignment in `dangling()`.
- Uses `crate::convert::From` and `crate::fmt` for standard trait integration.

## Integration points
- Designed for internal ownership-bearing structures such as `Box`, `Vec`, `String`, and `HashMap`, which need a pointer field that behaves "as if" it owns `T`.
- Converts cleanly from `&mut T`, reflecting the requirement that uniqueness starts from exclusive access.
- Intended to be downgraded to `NonNull<T>` when APIs no longer want to carry ownership/aliasing meaning in the type.

## Risks
- The aliasing guarantee is entirely conventional; if a surrounding abstraction allows multiple active paths to the same referent, the `Send`/`Sync` assumptions become unsound.
- `dangling()` has the same sentinel risk as `NonNull::dangling()`: it is aligned and non-null but may accidentally equal a valid address.
- Because this is `#[doc(hidden)]` and `#[unstable(feature = "ptr_internals")]`, external use is discouraged; misuse would create subtle UB in container internals.

## Test/build signals
- The file is purely unstable internal API, marked `feature = "ptr_internals"` with reason text steering users to `NonNull`.
- No local tests exist; confidence comes from compiler/std usage and from the fact that many core containers depend on these invariants remaining correct.
