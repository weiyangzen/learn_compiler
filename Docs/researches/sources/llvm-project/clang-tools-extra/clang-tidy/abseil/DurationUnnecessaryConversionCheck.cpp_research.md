# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationUnnecessaryConversionCheck.cpp

## Purpose
removes conversions where an `absl::Duration` is converted to a number and immediately converted back.

## Important APIs/Data Structures
- `DurationUnnecessaryConversionCheck::registerMatchers`
- `DurationUnnecessaryConversionCheck::check`

Diagnostics and rewrite messages:
- `remove unnecessary absl::Duration conversions`

Matched names and API spellings:
- `::absl::FDivDuration`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"DurationUnnecessaryConversionCheck.h"`, `"DurationRewriter.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Tooling/FixIt.h"`. Matched API spellings include `::absl::FDivDuration`. Uses shared Abseil duration/time rewrite helpers.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-duration-unnecessary-conversion` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
