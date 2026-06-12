# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/access/ssize.cc

## Purpose
Checks `std::ranges::ssize` signed-size deduction, disabled-sized-range fallback, LWG 3403 behavior, and large integer return types.

## Important APIs/Data Structures
- Key APIs: `std::ranges::begin`, `std::ranges::end`, `std::ranges::size`, `std::ranges::ssize`.
- Local helper types/aliases: `R5`, `R`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
`main()` drives the scenario by calling `test01()`, `test02()`, `test04()`, `test05()`, `test06()`, `test07()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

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
- `VERIFY` count: 6; `static_assert` count: 9.
