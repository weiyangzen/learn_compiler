# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/deref.rs

## Purpose
This file defines the `Deref` and `DerefMut` traits, which power explicit `*` dereferencing and compiler-driven deref coercions, plus the internal `Receiver` marker used for method receivers without `arbitrary_self_types`.

## Important APIs/data structures
- `trait Deref` with associated type `Target` and method `deref(&self) -> &Target`.
- `trait DerefMut: Deref` with method `deref_mut(&mut self) -> &mut Target`.
- Negative impl `!DerefMut for &T`, preventing immutable references from being treated as mutable deref targets.
- `trait Receiver`, empty lang item used to mark legal method receiver types.
- Built-in impls:
  - `Deref for &T`
  - `Deref for &mut T`
  - `DerefMut for &mut T`
  - `Receiver` for `&T` and `&mut T`

## Control flow
- There is very little runtime logic: reference impls simply return the underlying reference.
- Most of the file’s importance is in trait signatures, lang items, and documented coercion semantics rather than computation.

## Dependencies
- Compiler lang items `deref`, `deref_mut`, and `receiver`.
- rustc diagnostic items for `deref_target` and `deref_method`.
- Negative impl support and trait system rules enforced by the compiler.

## Integration points
- Central to method resolution, auto-deref, coercions from smart pointers, and indexing through wrapper pointer types.
- Re-exported by `ops/mod.rs` and expected by smart pointers such as `Box`, `Rc`, `Pin`, and user-defined pointer wrappers.
- `Receiver` integrates with object-safe/self-type receiver checking in compiler-driven dispatch.

## Risks
- The file documents a strong semantic expectation that deref should not fail; violating that in downstream impls produces confusing implicit failures.
- Changes here would have broad compiler impact because deref coercion is used pervasively in method calls and borrow checking.
- The negative impl is subtle but important for preserving mutability soundness.

## Test/build signals
- The module contains detailed docs and examples for both immutable and mutable dereferencing.
- There are no local unit tests, but the traits are exercised constantly by virtually all Rust code using references and smart pointers.
- Stable lang-item status indicates a high-compatibility, high-regression-cost surface.
