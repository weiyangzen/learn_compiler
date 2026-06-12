# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseIntegerSignComparisonCheck.cpp

## Purpose
Implements `modernize-use-integer-sign-comparison`, replacing signed/unsigned integer comparisons with `std::cmp_*` or Qt `q20::cmp_*`.

## Important APIs/Data Structures
Uses matchers over `BinaryOperator`, implicit/explicit casts, integer `QualType`s, and helper `parseOpCode`. `utils::IncludeInserter` inserts `<utility>` or `<QtCore/q20utility.h>`.

## Control Flow
The matcher finds comparison operators between signed and unsigned integer expressions, excluding char, bool, enum, and template instantiations. `check` skips cases where the signed operand is statically known nonnegative, computes replacement ranges around optional explicit casts, maps the operator to a compare function, replaces `lhs op rhs` with `cmp(lhs, rhs)`, and inserts the required header.

## Dependencies
Depends on AST expressions/matchers, lexer token ranges, and include insertion.

## Integration Points
Registered as `modernize-use-integer-sign-comparison`. Options are `IncludeStyle` and `EnableQtSupport`. Language support is C++20 or C++17 with Qt support enabled.

## Risks
Range rewriting around explicit casts is delicate. Empty header/namespace strings are possible only when language gating prevents unsupported modes. Constant evaluation suppresses some true-positive-looking comparisons.

## Test/Build Signals
Tests should cover all comparison operators, explicit casts on either side, nonnegative constants, excluded char/bool/enum, C++20 standard header, Qt C++17 mode, and include insertion.
