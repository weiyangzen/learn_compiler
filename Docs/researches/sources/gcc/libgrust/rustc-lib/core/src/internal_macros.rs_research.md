# Research: sources/gcc/libgrust/rustc-lib/core/src/internal_macros.rs

## Purpose
This file defines reusable internal macros that generate by-reference operator forwarding impls and named zero-sized function-object types. They reduce boilerplate across `core` operator and callable implementations.

## Important APIs/data structures
- `forward_ref_unop!`: implements unary operator traits for `&T` based on `T`.
- `forward_ref_binop!`: implements binary operator traits for `&T op U`, `T op &U`, `&T op &U` based on `T op U`.
- `forward_ref_op_assign!`: implements `T op= &U` based on `T op= U`.
- `impl_fn_for_zst!`: creates a named zero-sized type and implements `Fn`, `FnMut`, and `FnOnce` for it.

## Control flow
- These are compile-time code generation macros, not runtime logic.
- Operator-forwarding macros dereference `Copy` operands and delegate to the underlying trait method.
- `impl_fn_for_zst!` expands to:
  - a named ZST declaration,
  - `Fn::call`,
  - `FnMut::call_mut` delegating to `Fn::call`,
  - `FnOnce::call_once` delegating to `Fn::call`.

## Dependencies
- Depends on traits passed in by macro invocation sites, including operator traits and callable traits.
- Uses `extern "rust-call"` ABI for generated callable impls.

## Integration points
- Intended for internal reuse across other `core` modules that need reference operator forwarding without repeating impl matrices.
- `impl_fn_for_zst!` supports compiler/library patterns that want a named closure-like type instead of an anonymous closure.

## Risks
- These macros assume the underlying value types are `Copy`; misuse at invocation sites would generate incorrect or uncompilable code.
- `impl_fn_for_zst!` touches the `Fn` trait family and `rust-call` ABI, both of which are tightly coupled to compiler behavior.
- Because these are broad boilerplate generators, a bug in one macro can replicate across many trait impls.

## Test/build signals
- The macros are internal and mostly validated indirectly by the modules that invoke them.
- Stability annotations on macro-generated impl defaults indicate they are used in long-standing standard behavior, especially for operator-by-reference support.
