# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/ComparisonInTempFailureRetryCheck.cpp

## Purpose
reports top-level comparisons passed into `TEMP_FAILURE_RETRY`-style macros.

## Important APIs/Data Structures
- `ComparisonInTempFailureRetryCheck::ComparisonInTempFailureRetryCheck`
- `ComparisonInTempFailureRetryCheck::storeOptions`
- `ComparisonInTempFailureRetryCheck::registerMatchers`
- `ComparisonInTempFailureRetryCheck::check`
- `RetryMacros`

Diagnostics and rewrite messages:
- `top-level comparison in %0`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"ComparisonInTempFailureRetryCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-comparison-in-temp-failure-retry` should cover positive matches, negative matches, and diagnostic wording. Option tests should cover default and non-default configuration serialization.
