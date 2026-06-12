# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/discard_block_engine/operators/inequal.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::discard_block_engine`. It checks `operator!=` semantics for distinguishable objects.

## Important APIs/Data Structures
- Primary headers under test: <random>.
- Key standard-library symbols exercised: std::discard_block_engine, std::subtract_with_carry_engine.
- Testsuite helper dependencies: <testsuite_hooks.h>.

## Control Flow
- The runtime path is linear: `main` dispatches test01, and those helpers perform the assertions. The observable signal comes from 2 `VERIFY` checks, 0 `static_assert`s, and 0 `EXPECT_*` checks.

## Dependencies
- Direct includes: <random>, <testsuite_hooks.h>.
- DejaGNU directives: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.

## Risks
- The test is small and targeted, so its main risk is narrow scope: it locks down one contract slice but not adjacent behaviors.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }.
- Assertion surface: `2` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01, main.
