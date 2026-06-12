# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/IntegerDivisionCheck.cpp

## Purpose
Implements detection of integer division whose result is immediately used in a floating-point context, where the fractional part has already been lost.

## Important APIs/Data Structures
The matcher binds the integer division as `IntDiv` and the surrounding floating conversion as `FloatCast`. It defines reusable matcher fragments for integer-typed binary/unary/call/cast operands.

## Control Flow
`registerMatchers` finds binary `/` expressions over integer types underneath an implicit or explicit conversion to floating point, excluding contexts that keep the computation integral. `check` emits a warning at the division expression.

## Dependencies
Depends on the local header and `ASTMatchFinder`. It uses builtin type matchers, binary operator matchers, call/cast expression matchers, and clang-tidy diagnostics.

## Integration Points
Integrated as a pure expression AST check. It has no fix-it because the correct repair could cast either operand, change types, or intentionally keep truncation.

## Risks
The check can warn on intentional integer quotient calculations later stored in floating variables. It may miss cases hidden behind helper functions or overloaded operators because it focuses on built-in integer division expressions.

## Test/Build Signals
Tests should cover assignment to float/double, function arguments, explicit casts, integer-only uses, mixed operands with one floating operand, overloaded division, and macro sources. Build signals include matcher binding stability.
