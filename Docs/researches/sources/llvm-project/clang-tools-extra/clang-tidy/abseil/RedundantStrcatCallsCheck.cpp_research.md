# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/RedundantStrcatCallsCheck.cpp

## Purpose
flattens nested `absl::StrCat` calls under `StrCat` or `StrAppend`.

## Important APIs/Data Structures
- `StrCatCheckResult`
- `one`
- `removeCallLeaveArgs`
- `processArgument`
- `processCall`
- `RedundantStrcatCallsCheck::check`

Diagnostics and rewrite messages:
- `multiple calls to 'absl::StrCat' can be flattened into a single call`

Matched names and API spellings:
- `::absl::StrCat`
- `::absl::StrAppend`
- `AlphaNum`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"RedundantStrcatCallsCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `<deque>`. Matched API spellings include `::absl::StrCat`, `::absl::StrAppend`, `AlphaNum`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-redundant-strcat-calls` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
