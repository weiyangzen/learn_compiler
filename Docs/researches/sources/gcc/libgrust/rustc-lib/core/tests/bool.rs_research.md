# Research: sources/gcc/libgrust/rustc-lib/core/tests/bool.rs

## Purpose
This file verifies the convenience conversion APIs from `bool` to `Option<T>` using eager and lazy forms.

## Important APIs/data structures
- `bool::then_some`.
- `bool::then`.
- `Option`.

## Control flow
- The single test asserts false yields `None` and true yields `Some(0)` for both eager and closure-based forms.

## Dependencies
- No imports are needed; it relies on inherent methods on `bool` and standard `Option`.

## Integration points
- Documents ergonomic control-flow helpers that are commonly used in iterator pipelines and conditional construction.

## Risks
- Coverage is minimal and does not test closure laziness explicitly beyond the returned value.
- Any regression in signature or truth-table behavior would be caught immediately, but side-effect timing would not.

## Test/build signals
- Indicates both methods are expected stable surface behavior on `bool`.
- The tiny focused test acts as a direct API contract check.
