# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/unsize.rs

## Purpose
This file defines the unstable marker traits that permit pointer-like unsizing coercions and object-safe receiver dispatch: `CoerceUnsized` and `DispatchFromDyn`.

## Important APIs/data structures
- `trait CoerceUnsized<T: ?Sized>`: empty marker indicating that a pointer/wrapper can unsize its pointee.
- `trait DispatchFromDyn<T>`: empty marker used in object-safety and receiver-dispatch checks.
- Built-in impl matrix for references and raw pointers:
  - `&mut T` to `&mut U`, `&U`, `*mut U`, `*const U`
  - `&T` to `&U`, `*const U`
  - `*mut T` to `*mut U`, `*const U`
  - `*const T` to `*const U`
- Matching `DispatchFromDyn` impls for `&`, `&mut`, `*const`, and `*mut`.

## Control flow
- There is no runtime logic. These traits exist solely as type-system markers that the compiler consults when performing coercions and validating dispatch receivers.
- The impls are conditional on `T: Unsize<U>`, delegating the actual “can this widen to a DST or trait object?” decision to the compiler-managed `Unsize` trait.

## Dependencies
- `crate::marker::Unsize`.
- Compiler lang items `coerce_unsized` and `dispatch_from_dyn`.
- DST coercion and object-safety machinery in rustc.

## Integration points
- Used by smart pointers and wrapper types that want `Box<T> -> Box<dyn Trait>`-style coercions or custom receiver dispatch.
- Re-exported from `ops/mod.rs` behind unstable feature gates.
- Works with `Deref`-style pointer abstractions but occupies a separate coercion-specific layer.

## Risks
- These traits are unsafe in the broader semantic sense even though they are not declared `unsafe`: bad impls in downstream pointer wrappers can break layout assumptions or dispatch soundness.
- The rules for custom impl eligibility are subtle, especially the “single non-phantom field” requirement described in docs.
- Because the traits are compiler hooks, apparently small signature or impl changes can have large type-system consequences.

## Test/build signals
- The file is mostly explanatory docs plus marker impls; there is no local test module.
- Compiler feature tests for DST coercion and object-safe dispatch are the main external validation signal.
- Unstable status and lang-item attributes show this area is specialized and tightly coupled to rustc internals.
