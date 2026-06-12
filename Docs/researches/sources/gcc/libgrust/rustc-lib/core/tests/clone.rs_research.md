# Research: sources/gcc/libgrust/rustc-lib/core/tests/clone.rs

## Purpose
This file checks basic `Clone` behavior for references and boxed values, including `clone_from`.

## Important APIs/data structures
- Reference cloning for `&i32`.
- `Box<T>::clone_from`.

## Control flow
- `test_borrowed_clone` clones a shared reference and asserts the dereferenced value is unchanged.
- `test_clone_from` clones one boxed integer into another and verifies the destination value updates.

## Dependencies
- Relies on `Clone` implementations provided by core language primitives and `Box`.

## Integration points
- Confirms common `Clone` behavior that generic code assumes for borrowed references and owned heap values.

## Risks
- Coverage is intentionally narrow and does not explore allocation reuse, self-cloning, or custom `Clone` implementations.

## Test/build signals
- Serves as a minimal regression check for fundamental `Clone` semantics.
