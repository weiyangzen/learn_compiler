# Research: sources/gcc/libgrust/rustc-lib/core/tests/ops.rs

## Purpose
Exercises `core::ops` range types and range syntax, including iterator behavior, emptiness checks, bound cloning, and parsing of the language-level range expressions.

## Important APIs/data structures
- `Range`, `RangeFrom`, `RangeTo`, `RangeFull`, `RangeInclusive`
- `Bound::{Unbounded, Included, Excluded}` and `Bound::cloned()`
- Range syntax such as `a..b`, `a..`, `..b`, `..`, and inclusive ranges.

## Control flow
Each `#[test]` constructs one or more range values and validates observable behavior. Iterator-oriented tests use `for` loops, `enumerate`, `take`, or direct `next`/`next_back` calls. Syntax tests compile a variety of range expressions, including references and mixed borrowed lifetimes, to ensure the parser and type inference accept them. The `is_empty` coverage includes floating-point corner cases such as infinities, negative zero, and `NaN`.

## Dependencies
- Depends on `core::ops` range and bound types.
- Uses standard iterator adapters and basic assertions.

## Integration points
- Acts as a specification layer for core range semantics that other library code can rely on.
- Covers both value-level APIs and Rust syntax lowering for ranges.

## Risks
- Tests are intentionally light for `RangeTo` and `RangeFull`, so subtle regressions in those marker types could go unnoticed if they do not affect construction.
- Floating-point emptiness semantics are locked in here; any attempt to reinterpret `NaN` handling would cascade into test failures.

## Test/build signals
- Multiple direct unit tests validate both compilation of range syntax and runtime iterator behavior.
- Absence of helper macros keeps failures local and easy to interpret.
