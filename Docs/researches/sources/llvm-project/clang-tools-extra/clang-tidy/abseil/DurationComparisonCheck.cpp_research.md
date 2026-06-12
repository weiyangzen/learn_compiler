# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationComparisonCheck.cpp

## Purpose
`DurationComparisonCheck.cpp` rewrites comparisons involving Abseil duration conversion functions so comparison happens between `absl::Duration` expressions.

## Important APIs/Data Structures
Important APIs are `registerMatchers()`, `check()`, `comparisonOperatorWithCallee()`, `durationConversionFunction()`, `getScaleForDurationInverse()`, `rewriteExprFromNumberToDuration()`, and `isInMacro()`.

## Control Flow
The matcher binds comparison operators whose callee side contains an Abseil duration conversion function. `check()` maps the conversion function to a scale, skips either side if it is in a macro, rewrites both operands through the duration rewriter, and replaces the whole comparison with `<lhs-duration> <op> <rhs-duration>`.

## Dependencies
It depends on AST matchers, optional scale lookup, `BinaryOperator` opcode spelling, and shared duration rewriter helpers.

## Integration Points
The check is registered as `abseil-duration-comparison`; it reuses the same scale maps as conversion-cast and arithmetic checks.

## Risks
Both sides are always passed through the rewriter, so source-text fidelity depends on helper behavior. Macro operands suppress the fix entirely. The check relies on matcher helpers in `DurationRewriter.h` to identify relevant comparisons.

## Test/Build Signals
Test signals include comparisons against numeric literals, comparisons of two converted durations, preservation of comparison operators, no fix when operands are macro-derived, and use of `ZeroDuration()` for zero literals.

