# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/access/size_neg.cc

## Purpose
Negative coverage for `std::ranges::size` on unbounded arrays.

## Important APIs/Data Structures
- Key APIs: `std::ranges::size`.

## Control Flow
The file is compile-only: it succeeds by parsing or instantiating declarations around `test01` rather than by executing a runtime harness.

## Dependencies
- Headers: `<ranges>`.

## Integration Points
This file integrates with the ranges access CPO layer, the `testsuite_iterators.h` fake ranges, and standard defect-report expectations around lookup order and borrowed-range behavior.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++20 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Diagnostic directives: 1 `dg-error` markers and 0 `dg-prune-output` filters.
