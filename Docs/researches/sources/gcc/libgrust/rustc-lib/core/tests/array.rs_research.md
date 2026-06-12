# Research: sources/gcc/libgrust/rustc-lib/core/tests/array.rs

## Purpose
This test file covers array trait support and iterator behavior in `core`, including fixed-size array slicing, conversions from references, slice-to-array `TryFrom`, owned array iteration, panic/drop safety, mapping, defaults, and interior-mutability use inside arrays.

## Important APIs/data structures
- `core::array::{self, FixedSizeArray, IntoIter}`.
- `TryFrom` for `&[T] -> &[T; N]`.
- Array methods and traits: `default`, `map`, iteration, `rev`, `nth`, `last`, `count`, `len`, `is_empty`, `clone`, `Debug`.
- Local drop-tracking helpers using `Cell`, `AtomicUsize`, `Drop`, and panic capture.

## Control flow
- Early tests validate view/conversion helpers: `FixedSizeArray`, `from_ref`, `from_mut`, and slice `TryFrom`.
- The large middle section exhaustively probes `IntoIter` behavior: forward/backward iteration, cloning, fused semantics, exact-size reporting, flattening, formatting, and drop counts as elements are consumed or iterators are dropped.
- Panic-oriented tests use `catch_unwind` plus `#[should_panic]` to verify partial construction/destruction of defaulted arrays and mapped arrays does not leak elements.
- Later tests verify empty-array defaulting and an interior-mutability cycle example using `[Cell<Option<&B>>; 2]`.

## Dependencies
- Depends on `core::array`, `core::convert`, `core::cell`, `core::sync::atomic`, and `std::panic`.
- Uses both runtime assertions and panic expectations.

## Integration points
- Exercises the owned array iterator that feeds iterator combinators and `collect`.
- Validates array APIs used by generic code that expects arrays to behave like sized collections with safe ownership transfer.
- The drop-safety tests protect compiler-generated array initialization and transformation code paths.

## Risks
- `IntoIter` has subtle ownership and partial-drop invariants; regressions can leak or double-drop elements.
- Panic-safety tests depend on unwind support and are explicitly skipped on targets without suitable unwinding behavior.
- Some coverage uses unstable-looking internals such as `FixedSizeArray`, so API shifts could invalidate tests even if higher-level array behavior remains correct.

## Test/build signals
- Strong regression coverage around `IntoIter`, especially exact-size/fused semantics and destruction accounting.
- `#[should_panic(expected = "test succeeded")]` is used as a harness trick to validate cleanup on panic-capable targets.
- Empty-array default and `array.map` tests indicate these operations are intended stable surface behaviors.
