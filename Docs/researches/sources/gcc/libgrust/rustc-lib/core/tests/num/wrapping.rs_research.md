# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/wrapping.rs

## Purpose
Verifies that `core::num::Wrapping<T>` implements arithmetic, bitwise, assignment, shift, negation, and complement semantics consistently across signed and unsigned integer types.

## Important APIs/data structures
- `core::num::Wrapping<T>`
- Macros:
  - `wrapping_operation!`: checks value and reference forms of binary/unary operators.
  - `wrapping_assignment!`: checks assignment operators with owned and referenced RHS values.
  - `wrapping_test!`: generates one complete `#[test]` per integer type.
- Tested operators: `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`, unary `-`, unary `!`.

## Control flow
The file defines operator-checking helper macros, then uses `wrapping_test!` to generate tests for integer widths from `i8` through `usize`, with `i128` and `u128` skipped on `emscripten`. Each generated test creates canonical `zero`, `one`, `min`, and `max` values and asserts wraparound behavior at the type boundaries plus trait impl consistency for reference combinations and assignment operators.

## Dependencies
- Depends only on `core::num::Wrapping` and standard operator trait implementations.
- Uses target `cfg` gates for `emscripten`.

## Integration points
- Lives under the numeric test subtree and complements plain integer tests by validating the wrapper type’s trait surface.
- Confirms that `Wrapping<T>` reference impls match owned-value impls.

## Risks
- Coverage focuses on one-step boundary behavior and trait wiring; it does not exhaustively check multi-step arithmetic sequences.
- Platform gating around `i128`/`u128` means unsupported targets receive less coverage.

## Test/build signals
- Macro-generated tests across many integer types give broad compile-time and runtime confidence in `Wrapping<T>`.
- Failing assertions would point to trait-impl inconsistencies or incorrect wraparound semantics.
