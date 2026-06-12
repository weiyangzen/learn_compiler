# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationRewriter.cpp

## Purpose
`DurationRewriter.cpp` centralizes helper matchers and rewrite utilities for Abseil time and duration checks.

## Important APIs/Data Structures
Important APIs include `getDurationInverseForScale()`, `getDurationFactoryForScale()`, `getTimeFactoryForScale()`, `getTimeInverseForScale()`, `durationFactoryFunction()`, `durationConversionFunction()`, `timeConversionFunction()`, `comparisonOperatorWithCallee()`, `isLiteralZero()`, `stripFloatCast()`, `stripFloatLiteralFraction()`, `simplifyDurationFactoryArg()`, `getScaleForDurationInverse()`, `getScaleForTimeInverse()`, `rewriteExprFromNumberToDuration()`, `rewriteExprFromNumberToTime()`, and `isInMacro()`.

## Control Flow
The helper maps `DurationScale` values to factory and inverse conversion function names, recognizes Abseil duration/time conversion calls by matcher, detects literal zero including scalar init-list functional casts, simplifies floating casts and integral floating literals, and rewrites numeric expressions into duration/time expressions. Rewrite functions first undo complementary inverse calls, then special-case zero, then wrap source text in the appropriate Abseil factory. `isInMacro()` walks macro argument expansions toward the caller to decide whether a node remains macro-originated.

## Dependencies
It depends on its header, Clang AST matchers, tooling fix-it text extraction, source manager macro APIs, LLVM string maps/arrays, APSInt formatting, math for fractional checks, and optional utilities.

## Integration Points
This file is shared by `DurationAdditionCheck`, `DurationComparisonCheck`, `DurationConversionCastCheck`, `DurationFactoryFloatCheck`, and `DurationFactoryScaleCheck`, making it the common semantic map for Abseil duration unit rewrites.

## Risks
The helper functions rely on hard-coded Abseil API names and `DurationScale` enum ordering. Floating literal truncation refuses values at or above `1U << 31`. Source-text based fixes can preserve comments/formatting imperfectly. Macro detection is conservative to avoid unsafe fix-its.

## Test/Build Signals
Test signals include correct mapping for all six scales, detection of `absl::Hours`/`ToDoubleHours`/`FromUnixHours` families, zero rewrites to `ZeroDuration()` or `UnixEpoch()`, inverse-call unwrapping, float cast stripping, and macro-origin suppression behavior.

