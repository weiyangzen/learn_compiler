# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/access/empty.cc

## Purpose
Checks `std::ranges::empty` against `empty()`, `size()`, iterator/sentinel fallback, noexcept propagation, and lvalue treatment of subexpressions.

## Important APIs/Data Structures
- Key APIs: `std::ranges::empty`.
- Local helper types/aliases: `R`, `R2`, `E1`, `E2`, `E3`, `B`, `Incomplete`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
`main()` drives the scenario by calling `test01()`, `test02()`, `test03()`, `test04()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<ranges>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_iterators.h` provides fake iterator/range models for concept and category coverage.

## Integration Points
This file integrates with the ranges access CPO layer, the `testsuite_iterators.h` fake ranges, and standard defect-report expectations around lookup order and borrowed-range behavior.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++20 mode.
- `VERIFY` count: 6; `static_assert` count: 14.
- Regression tags present: PR libstdc++/100824.
