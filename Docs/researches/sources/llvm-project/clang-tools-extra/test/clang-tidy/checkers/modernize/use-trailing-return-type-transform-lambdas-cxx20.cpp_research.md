# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type-transform-lambdas-cxx20.cpp

## Purpose
This test validates lambda transformations for C++20 lambda features in `modernize-use-trailing-return-type`.

## Important APIs/Data Structures
The source defines a local `std::floating_point` concept and uses templated lambdas, generic lambdas with `requires`, `consteval`, `constexpr`, and `noexcept`.

## Control Flow
Each lambda returns a value without an explicit trailing return. The checker inserts `-> auto` or `-> int`, placing it before `requires` clauses and preserving specifiers such as `consteval`, `constexpr`, and `noexcept`.

## Dependencies
It runs in C++20-or-later mode with `-fno-delayed-template-parsing`.

## Integration Points
This test connects lambda syntax rewriting to C++20 template parameter lists, constraints, and lambda specifier ordering.

## Risks
The main risk is invalid ordering around `requires`: the trailing return must precede a lambda requires-clause. Multi-line constrained lambdas also test formatting stability.

## Test/Build Signals
`CHECK-MESSAGES` and multi-line `CHECK-FIXES` verify the inserted return types and exact line placement, especially for the complete constrained example.
