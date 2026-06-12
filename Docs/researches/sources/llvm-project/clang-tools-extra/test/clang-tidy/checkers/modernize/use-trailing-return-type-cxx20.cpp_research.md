# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type-cxx20.cpp

## Purpose
This test covers C++20-specific `modernize-use-trailing-return-type` cases.

## Important APIs/Data Structures
The file stubs `std::floating_point`, defines custom concepts, provides a minimal `std::strong_ordering`, tests defaulted comparison operators, and includes a non-type template parameter string literal helper.

## Control Flow
The test rewrites constrained placeholder return types, `decltype(auto)` with concepts, functions with trailing `requires`, defaulted comparison operators, and a literal operator template returning `decltype(Str)`.

## Dependencies
The RUN line uses C++20-or-later mode. The source includes `<utility>` and locally defines the minimal concept/comparison infrastructure needed by the syntax under test.

## Integration Points
It integrates the trailing-return rewrite with C++20 concepts, requires clauses, defaulted operators, and template literal operator syntax.

## Risks
Requires clauses and constrained `auto` placement are syntax-sensitive; moving the return type to the wrong side of `requires` can produce invalid C++20. Defaulted comparison operators must preserve `= default`.

## Test/Build Signals
Expected fix-its show exact placement of `->` return types before `requires` clauses and before function bodies/defaulting. Any parse or fix-it mismatch signals a C++20 syntax regression.
