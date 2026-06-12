# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/UpgradeDurationConversionsCheck.cpp

## Purpose
finds deprecated implicit `int64_t` conversions in Abseil duration arithmetic and factories.

## Important APIs/Data Structures
- `UpgradeDurationConversionsCheck::registerMatchers`
- `UpgradeDurationConversionsCheck::check`

Matched names and API spellings:
- `::absl::Duration`
- `operator*=`
- `::absl::operator*`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"UpgradeDurationConversionsCheck.h"`, `"DurationRewriter.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`. Matched API spellings include `::absl::Duration`, `operator*=`, `::absl::operator*`. Uses shared Abseil duration/time rewrite helpers.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-upgrade-duration-conversions` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
