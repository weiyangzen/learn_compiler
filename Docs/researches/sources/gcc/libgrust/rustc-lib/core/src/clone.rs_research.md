# Research: sources/gcc/libgrust/rustc-lib/core/src/clone.rs

## Purpose
This file defines the `Clone` trait, its derive macro hook, derive-only assertion helpers, and core implementations for primitive and pointer/reference types. It is the foundational duplication contract for types that can produce owned copies of themselves.

## Important APIs/Data Structures
- `Clone` requires `fn clone(&self) -> Self` and provides a default `clone_from(&mut self, source: &Self)`.
- `pub macro Clone($item:item)` is the compiler builtin derive entry point.
- `AssertParamIsClone` and `AssertParamIsCopy` are hidden derive-support marker structs.
- The internal `impls` module defines `Clone` for primitive scalars, raw pointers, shared references, and the never type, while explicitly marking `&mut T` as `!Clone`.

## Control Flow
- The default `clone_from` implementation simply assigns `*self = source.clone()`, but types can override it to reuse allocations/resources.
- Primitive and pointer/reference impls all return `*self`, expressing that cloning is just a bitwise/value copy for those categories.
- There is no runtime derive logic in this file; the derive macro is compiler built-in.

## Dependencies
- The file mostly depends on language items and compiler support rather than other Rust modules.
- The derive helper structs rely on `crate::marker::PhantomData`.

## Integration Points
- Every cloneable type in the standard library and user code relies on this trait definition.
- Derive infrastructure uses the hidden assertion structs to prove that each field of a derived type satisfies the required bounds.
- The explicit `!Clone for &mut T` integrates with the aliasing model enforced elsewhere in `core`.

## Risks
- `clone_from` can be performance-sensitive; leaving the default is correct but may cause avoidable allocations in resource-owning types.
- The derive-only helper structs are public-but-hidden unstable hacks; accidental user reliance would be fragile.
- The distinction between cloneable shared references and non-cloneable mutable references is semantically critical and easy for readers to overlook.

## Test/Build Signals
- The trait and most primitive impls are stable; the never-type impl remains unstable.
- The file’s main correctness signal is the tight, explicit set of primitive impls plus the language-level derive hook, rather than internal tests or complex control flow.
