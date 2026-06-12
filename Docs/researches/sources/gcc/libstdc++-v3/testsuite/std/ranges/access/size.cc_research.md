# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/access/size.cc

## Purpose
Validates `std::ranges::size` across arrays, member size, ADL size, iterator-difference fallback, disabled-sized-range cases, and PR 100824 behavior.

## Important APIs/Data Structures
- Key APIs: `std::ranges::begin`, `std::ranges::end`, `std::ranges::size`.
- Local helper types/aliases: `Incomplete`, `R`, `R3`, `R5`, `A`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
`main()` drives the scenario by calling `test01()`, `test02()`, `test03()`, `test04()`, `test05()`, `test06()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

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
- `VERIFY` count: 10; `static_assert` count: 17.
- Regression tags present: PR libstdc++/100824.
