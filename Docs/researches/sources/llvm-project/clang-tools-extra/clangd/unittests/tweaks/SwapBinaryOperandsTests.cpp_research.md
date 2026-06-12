# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/SwapBinaryOperandsTests.cpp

## Purpose
Tests `SwapBinaryOperands`, which swaps operands of binary comparisons and adjusts operator direction where needed.

## Important APIs/data structures
Uses `TWEAK_TEST(SwapBinaryOperands)`, `Context`, `ExtraArgs`, availability macros, and `apply` comparisons.

## Control flow
The test applies swaps at different cursor positions in operators and operands, checks pointer/null and comparison rewrites, validates multiline preservation, and rejects unsupported C++20 comparison categories.

## Dependencies
Depends on clang expression parsing, operator token source ranges, gtest/gmock, and `TweakTesting`.

## Integration points
Validates tweak selection over binary operators inside function context and edit rendering that preserves comments and newlines.

## Risks
Operator inversion (`>=` to `<=`), macro/comment boundaries, overloaded comparisons, and three-way comparisons are sensitive. Exact formatting expectations amplify small edit-range changes.

## Test/build signals
Passing tests confirm both availability and exact swapped expression text.
