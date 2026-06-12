# Research: sources/gcc/libgrust/rustc-lib/core/src/fmt/float.rs

## Purpose
This file implements `Debug`, `Display`, `LowerExp`, and `UpperExp` formatting for `f32` and `f64`. It translates formatter flags and precision settings into calls into `crate::num::flt2dec` conversion routines.

## Important APIs/data structures
- Helper functions:
  - `float_to_decimal_common_exact`
  - `float_to_decimal_common_shortest`
  - `float_to_decimal_common`
  - `float_to_exponential_common_exact`
  - `float_to_exponential_common_shortest`
  - `float_to_exponential_common`
- `floating!` macro generates trait impls for `f32` and `f64`.
- Uses `MaybeUninit` arrays for temporary digit/part buffers.
- Uses `flt2dec::Formatted` parts indirectly through `Formatter::pad_formatted_parts`.

## Control flow
- Decimal formatting chooses sign behavior first, distinguishing normal minus handling from negative-zero-preserving modes.
- If precision is set, exact formatting routines are used; otherwise shortest-representation routines are used.
- Exponential formatting similarly switches between exact and shortest paths, with exact mode adding one to precision to account for the leading integral digit.
- Final rendering is delegated to `Formatter::pad_formatted_parts`, which applies width/alignment/padding.

## Dependencies
- `crate::fmt::{Debug, Display, Formatter, LowerExp, Result, UpperExp}`
- `crate::mem::MaybeUninit`
- `crate::num::flt2dec` including Grisu strategy helpers and `DecodableFloat`

## Integration points
- This is the float-specific backend for trait definitions in `fmt/mod.rs`.
- It relies on `flt2dec` to produce structural formatted parts rather than building strings directly.
- The negative-zero distinction matters for `Debug` vs `Display`: `Debug` preserves raw `-0.0` semantics via different sign modes.

## Risks
- Buffer sizing must remain consistent with `flt2dec` maximum output requirements; incorrect assumptions would be memory-unsafe.
- Formatting correctness depends on nuanced sign handling, especially around `+` and negative zero.
- The file uses `inline(never)` deliberately to cap stack usage at call sites; inlining policy changes could regress code size or stack behavior.

## Test/build signals
- Stable trait impls for primitive floats indicate high compatibility expectations.
- The design clearly assumes dedicated tests in `flt2dec` and `fmt` integration suites rather than local unit tests.
- Comments about stack usage are a build/performance signal, not just functional behavior.
