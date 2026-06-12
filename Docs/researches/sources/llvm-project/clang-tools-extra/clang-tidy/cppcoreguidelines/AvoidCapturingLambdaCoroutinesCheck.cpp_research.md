# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidCapturingLambdaCoroutinesCheck.cpp

## Purpose
Implements C++20 Core Guidelines CP.51 detection for coroutine lambdas with captures.

## Important APIs/data structures
Defines matchers `hasCoroutineBody`, `hasCaptures`, `hasDeducingThis`, option `AllowExplicitObjectParameters`, language support, and diagnostics.

## Control flow
The matcher selects lambda expressions with nonempty captures and coroutine bodies, optionally excluding lambdas with explicit object parameters. `check()` reports the closure-lifetime/use-after-free risk.

## Dependencies
Uses AST matchers, `CoroutineBodyStmt`, lambda capture APIs, and clang-tidy option storage.

## Integration points
Registered by the listed CppCoreGuidelines module as `cppcoreguidelines-avoid-capturing-lambda-coroutines` and built by its CMake file.

## Risks
The diagnostic is syntactic and does not prove closure lifetime; the explicit-object-parameter option intentionally trades false positives for possible false negatives.

## Test/build signals
Tests should cover C++20 gating, capturing/noncapturing coroutine lambdas, explicit object parameters, option behavior, and non-coroutine lambdas.
