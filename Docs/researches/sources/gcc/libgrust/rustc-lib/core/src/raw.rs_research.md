# Research: sources/gcc/libgrust/rustc-lib/core/src/raw.rs

## Purpose
This file exposes raw layout shims for compiler built-in types, specifically trait objects. Its role is not to define runtime behavior, but to provide an ABI-matching struct that unsafe code can transmute to and from when inspecting trait object internals.

## Important APIs/data structures
- `pub struct TraitObject { pub data: *mut (), pub vtable: *mut () }`
- The struct is `#[repr(C)]`, `Copy`, and `Clone`, which is the core promise that its field order and layout match the compiler’s trait-object representation.

## Control flow
- There is effectively no runtime control flow in this file.
- The module-level documentation explains the expected usage pattern:
  - transmute a concrete trait object into `TraitObject`
  - inspect or replace the `data` pointer while reusing a compatible `vtable`
  - transmute back into a trait object
- Safety depends entirely on matching the data pointer with the correct vtable for the pointee type.

## Dependencies
- The file is largely self-contained.
- Documentation references `crate::intrinsics::transmute` and states alignment with `rustc_middle::ty::layout`.

## Integration points
- Integrates with compiler ABI decisions for fat pointers to `dyn Trait`.
- Acts as a bridge for unsafe reflection-like code that cannot name "all trait objects" generically but needs access to their low-level representation.
- Any code using this type is necessarily tied to trait-object layout guarantees defined by the compiler backend and type layout machinery.

## Risks
- Constructing a `TraitObject` with a mismatched `data` pointer and `vtable` is explicitly called out as highly likely to cause UB.
- Because the type is only a layout mirror, callers can easily overestimate its power; editing this struct does not alter actual trait-object layout.
- All practical use requires `transmute`, so there is no safe API surface to constrain misuse.

## Test/build signals
- The module is unstable under `feature = "raw"`.
- Validation is mostly structural: ABI agreement with compiler layout rules and rustdoc examples showing correct transmute-based inspection/synthesis patterns.
- No executable tests are present in the file.
