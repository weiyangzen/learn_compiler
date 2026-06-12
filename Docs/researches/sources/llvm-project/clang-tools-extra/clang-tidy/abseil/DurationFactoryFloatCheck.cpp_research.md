# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationFactoryFloatCheck.cpp

## Purpose
`DurationFactoryFloatCheck.cpp` simplifies Abseil duration factory calls whose floating-point argument can be represented as an integer expression.

## Important APIs/Data Structures
Important APIs are `registerMatchers()`, `check()`, local `insideMacroDefinition()`, `durationFactoryFunction()`, `stripFloatCast()`, and `stripFloatLiteralFraction()`.

## Control Flow
The matcher finds duration factory calls whose first argument is a floating cast or floating literal. `check()` skips macro definitions and macro arguments, strips explicit floating casts when possible, otherwise converts floating literals with no fractional component to integer text, and replaces only the argument expression while emitting `use the integer version of absl::<factory>`.

## Dependencies
It depends on AST matchers, AST context, lexer file-char-range validation, optional rewriter helpers, and Clang tooling fix-its.

## Integration Points
The check is registered as `abseil-duration-factory-float` and uses shared helper logic from `DurationRewriter.cpp` for cast/literal simplification.

## Risks
The check intentionally does not alter fractional floating values. `insideMacroDefinition()` relies on `Lexer::makeFileCharRange()` validity, and macro arguments are ignored separately. Large integral floating literals may not be simplified by the helper.

## Test/Build Signals
Test signals include replacing `absl::Seconds(1.0)` with `absl::Seconds(1)`, stripping `double(x)` to `x`, no replacement for `1.5`, and no edits in macro definitions or macro arguments.

