# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/arith.rs

## Purpose
This file defines the core arithmetic operator traits and the built-in implementations for primitive numeric types. It is the language-facing contract behind `+`, `-`, `*`, `/`, `%`, unary `-`, and their assignment forms.

## Important APIs/data structures
- Traits: `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`.
- Assignment traits: `AddAssign`, `SubAssign`, `MulAssign`, `DivAssign`, `RemAssign`.
- Each trait exposes an associated `Output` type except the assignment traits, which mutate `self`.
- Macro families such as `add_impl!`, `sub_impl!`, `mul_impl!`, `div_impl_integer!`, `div_impl_float!`, and matching `*_assign_impl!` instantiate impls for primitive integers and floats.
- `#[lang = "..."]` items connect these traits to compiler operator desugaring.

## Control flow
- The file first declares each public trait with docs, diagnostics, and aliases, then uses small macros to generate primitive implementations.
- Primitive implementations are single-expression delegates to the actual built-in operators.
- `#[rustc_inherit_overflow_checks]` on integer arithmetic impls ensures runtime overflow behavior matches the current compilation mode instead of bypassing it inside trait dispatch.
- Assignment impls mutate through the native `+=`, `-=`, `*=`, `/=`, `%=` operators rather than re-expressing arithmetic manually.

## Dependencies
- Compiler lang items and rustc diagnostics attributes.
- Helper macros like `forward_ref_binop!`, `forward_ref_unop!`, and `forward_ref_op_assign!` to synthesize reference-based operator impls.
- Primitive numeric semantics supplied by the compiler backend rather than by logic in this file.

## Integration points
- Re-exported by `ops/mod.rs` as the public `core::ops` arithmetic surface.
- Consumed by closure/generic code, numeric wrappers like `Wrapping<T>`, and any user-defined type that overloads arithmetic operators.
- Compiler parsing and type checking route arithmetic expressions through these lang items.

## Risks
- Because the traits are lang items, signature changes would be compiler-breaking.
- Overflow semantics for integer impls rely on `rustc_inherit_overflow_checks`; removing or altering that would create mismatches between direct operators and trait calls.
- The file intentionally supports heterogenous `Rhs` types at the trait level, but primitive impl coverage is homogeneous; generic code can accidentally assume more than the built-ins provide.

## Test/build signals
- The module is rich in documentation examples, including generic trait-implementation patterns and panic examples in docs.
- There are no local unit tests; the main build signal is that arithmetic expressions, trait bounds, and primitive operator impls are fundamental to compiling nearly all Rust code.
- Stability attributes show these are long-established core APIs with wide compatibility expectations.
