# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/TimeComparisonCheck.cpp

## Purpose
rewrites comparisons involving `absl::ToUnix*` conversions to compare `absl::Time` values.

## Important APIs/Data Structures
- `TimeComparisonCheck::registerMatchers`
- `TimeComparisonCheck::check`

Diagnostics and rewrite messages:
- `perform comparison in the time domain`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"TimeComparisonCheck.h"`, `"DurationRewriter.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `<optional>`. Uses shared Abseil duration/time rewrite helpers.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-time-comparison` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
