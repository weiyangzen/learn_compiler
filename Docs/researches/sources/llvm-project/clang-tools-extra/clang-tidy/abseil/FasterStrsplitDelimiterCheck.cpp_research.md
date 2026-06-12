# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/FasterStrsplitDelimiterCheck.cpp

## Purpose
rewrites one-character string delimiters in `absl::StrSplit` or `absl::MaxSplits` to character literals.

## Important APIs/Data Structures
- `AST_MATCHER`
- `makeCharacterLiteral`
- `FasterStrsplitDelimiterCheck::registerMatchers`
- `FasterStrsplitDelimiterCheck::check`

Diagnostics and rewrite messages:
- `%select{absl::StrSplit()|absl::MaxSplits()}0 called with a string`

Matched names and API spellings:
- `::absl::string_view`
- `::absl::ByAnyChar`
- `::absl::StrSplit`
- `::absl::MaxSplits`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"FasterStrsplitDelimiterCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Tooling/FixIt.h"`, `<optional>`. Matched API spellings include `::absl::string_view`, `::absl::ByAnyChar`, `::absl::StrSplit`, `::absl::MaxSplits`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-faster-strsplit-delimiter` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
