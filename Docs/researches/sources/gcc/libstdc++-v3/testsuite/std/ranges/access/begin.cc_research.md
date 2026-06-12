# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/access/begin.cc

## Purpose
Validates `std::ranges::begin` resolution across arrays, member begin, ADL begin, borrowed ranges, return types, and noexcept propagation.

## Important APIs/Data Structures
- Key APIs: `std::ranges::begin`.
- Local helper types/aliases: `X`, `R`, `RV`, `RR`, `A`.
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
Several custom ranges intentionally lie about borrowed-range safety to stress lookup rules, so future changes must avoid normalizing away the dangling-edge scenarios these tests encode.

## Test/Build Signals
- `dg-do run` in C++20 mode.
- `VERIFY` count: 12; `static_assert` count: 20.
