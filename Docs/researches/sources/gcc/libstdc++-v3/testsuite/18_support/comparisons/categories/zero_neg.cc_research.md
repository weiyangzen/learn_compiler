# Research: sources/gcc/libstdc++-v3/testsuite/18_support/comparisons/categories/zero_neg.cc

## Purpose
This negative compile test checks the special `== 0` comparison rules for the C++20 ordering category types and rejects non-literal-zero arguments.

## Important APIs/Data Structures
The key data structures are `std::partial_ordering`, `std::weak_ordering`, and `std::strong_ordering`, plus the `PtrConv` helper used to stress invalid conversions.

## Control Flow
The function `test01()` enumerates accepted and rejected comparison forms. Expected diagnostics are attached to nonzero integer, constexpr variable, pointer, and user-defined-conversion cases.

## Dependencies
Dependencies are `<compare>`, C++20 mode, and dg expected-error/prune-output directives.

## Integration Points
It guards a subtle part of the ordering-category specification where permissive conversions would silently violate the standard.

## Risks
Negative tests are sensitive to compiler diagnostic wording, and the file explicitly notes one currently accepted `nullptr` corner case.

## Test/Build Signals
Negative compile signal: // { dg-options "-Wno-unused-result" }; // { dg-do compile { target c++20 } }.
