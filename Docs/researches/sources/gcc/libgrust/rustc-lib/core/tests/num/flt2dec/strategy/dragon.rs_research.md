# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/strategy/dragon.rs

## Purpose
This file is the Dragon strategy's adapter into the shared flt2dec harness. It checks one algorithm-specific helper (`mul_pow10`) and then reuses the parent module's shortest/exact sanity suites and string-format suites against the Dragon formatter implementation.

## Important APIs and Data Structures
Direct imports are `core::num::bignum::Big32x40 as Big` and `core::num::flt2dec::strategy::dragon::*`. The shared parent exports used here are `f32_shortest_sanity_test`, `f64_shortest_sanity_test`, `more_shortest_sanity_test`, `f32_exact_sanity_test`, `f64_exact_sanity_test`, and the `to_*_test` string helpers.

## Control Flow
`test_mul_pow10` builds powers of ten incrementally and checks that `mul_pow10` agrees with repeated multiplication by `10`. The remaining tests are wrappers: they invoke the shared harness functions with `format_shortest` or `format_exact`. `exact_sanity_test` skips the `f64` branch on MSVC because of a documented historical `exp2` runtime bug, but still runs the `f32` branch.

## Dependencies
The file depends on the parent flt2dec module for all generic checks, on the Dragon strategy implementation in core, and on the private big-number helper for `mul_pow10`.

## Integration Points
This module is declared inside the `strategy` submodule of [`flt2dec/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/mod.rs). It is one side of the Dragon-vs-Grisu comparison used by [`random.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/random.rs).

## Risks
Most behavior is delegated, so failures here often mean either the shared harness changed or the Dragon implementation drifted. The MSVC note is important: some exact-format failures can come from the platform math library rather than Dragon itself.

## Test/Build Signals
Signals are a small number of `#[test]` wrappers plus one miri/emscripten/MSVC gating path. Passing here means Dragon satisfies the full shared flt2dec contract, not just its local helper.
