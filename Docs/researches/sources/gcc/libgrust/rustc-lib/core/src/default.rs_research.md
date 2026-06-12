# Research: sources/gcc/libgrust/rustc-lib/core/src/default.rs

## Purpose
This module defines the `Default` trait, the unstable free function `default()`, the compiler-built-in derive macro export for `Default`, and primitive default implementations. It is the canonical `core` source for "construct a reasonable initial value" behavior.

## Important APIs/data structures
- `pub trait Default: Sized { fn default() -> Self; }`
- `pub fn default<T: Default>() -> T`: unstable shorthand for `Default::default()`.
- `pub macro Default($item:item)`: compiler built-in derive entry point.
- `default_impl!` macro generates primitive impls for:
  - unit, `bool`, `char`
  - all integer primitives
  - `f32`, `f64`

## Control flow
- `default()` simply forwards to `Default::default()`.
- Primitive impls return compile-time literal defaults such as `0`, `false`, `'\x00'`, or `0.0`.
- The derive macro body is a compiler hook rather than Rust code in this file.

## Dependencies
- No internal module dependencies beyond core language items and compiler attributes.
- Uses `#[rustc_builtin_macro]` and `#[allow_internal_unstable(core_intrinsics)]` to integrate with the compiler derive pipeline.

## Integration points
- Used by struct update syntax and generic initialization patterns throughout the standard library ecosystem.
- The derive macro integrates with rustc codegen/expansion rather than ordinary macro_rules expansion.
- The free function is intended for feature-gated ergonomic use sites that prefer `default()` over `Default::default()`.

## Risks
- Primitive defaults are straightforward, but semantic misuse is easy: `Default` does not imply a universally safe or domain-correct value.
- The unstable free function can change or remain gated, so downstream code must feature-gate it.
- Compiler-builtin derive behavior is only declared here; actual derive semantics live elsewhere in the compiler, so readers should not expect to audit derive logic from this file alone.

## Test/build signals
- Stable since `1.0.0` for the trait and primitive impls, indicating very high compatibility expectations.
- The presence of a built-in macro export and extensive doctest examples suggests compile-time expansion tests are important.
- The file is small and declarative, so failures are more likely around derive integration than runtime logic.
