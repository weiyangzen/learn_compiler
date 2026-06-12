# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MisleadingCaptureDefaultByValueCheck.cpp

## Purpose
Implements warnings for lambdas that use by-value capture default while capturing `this`, which can mislead users about member capture semantics.

## Important APIs/data structures
Uses `lambdaExpr(hasAnyCapture(capturesThis()))`, helpers `findDefaultCaptureEnd` and `createReplacementText`, and fix-it replacement over the default capture segment.

## Control flow
The matcher binds lambdas that capture this. `check()` only warns when the capture default is `LCD_ByCopy`, determines whether `this` was implicit, constructs explicit capture replacement text for implicit captures and existing explicit captures, then emits a fix-it.

## Dependencies
Uses AST lambda capture APIs, lexer utilities for finding `&`, raw string streams, and AST matchers.

## Integration points
Registered as `cppcoreguidelines-misleading-capture-default-by-value` in the listed module.

## Risks
Fix-it generation must preserve separators and reference markers; complex capture lists can stress source range selection.

## Test/build signals
Tests should cover implicit/explicit `this`, mixed explicit captures, by-reference defaults, fix-it text, C++11 gating, and capture-list edge cases.
