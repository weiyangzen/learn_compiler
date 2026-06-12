# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/strategy/grisu.rs

## Purpose
This file is the Grisu strategy's test adapter. It validates Grisu-specific cached-power utilities and then runs the same shared shortest/exact and string-format suites that Dragon uses, allowing direct behavioral comparison.

## Important APIs and Data Structures
It imports `core::num::flt2dec::strategy::grisu::*` and the shared parent helpers from `super::super::*`. Important strategy-specific data include `CACHED_POW10`, `CACHED_POW10_FIRST_E`, `CACHED_POW10_LAST_E`, `ALPHA`, `GAMMA`, `cached_power`, and `max_pow10_no_more_than`.

## Control Flow
`test_cached_power` scans the full `f64` exponent window and asserts that the chosen cached power exponent always falls inside the expected `[low, high]` interval. `test_max_pow10_no_more_than` checks boundary behavior around powers of ten. The remaining tests simply route `format_shortest` or `format_exact` into the shared sanity and string-format harnesses, with the same MSVC skip for exact `f64` formatting and a `miri` ignore on the cached-power sweep.

## Dependencies
The file depends on the Grisu implementation, the parent flt2dec harness, and the crate root's `flt2dec` feature gates.

## Integration Points
Like Dragon, this file lives under the `strategy` submodule of [`flt2dec/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/mod.rs). Its optimized functions are also the "preferred" side in the equivalence tests from [`random.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/random.rs).

## Risks
The cached-power scan is implementation-specific and can fail if the table or interval logic changes even when outputs still look mostly correct. Exact formatting is additionally exposed to platform math-library quirks through the shared harness.

## Test/Build Signals
Signals are direct wrapper tests plus the exhaustive cached-power interval check. Passing means Grisu stays within its precomputed table bounds and matches the same high-level formatting contract as Dragon.
