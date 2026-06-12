# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/StrCatAppendCheck.cpp

## Purpose
suggests `absl::StrAppend` when code assigns `s = absl::StrCat(s, ...)`.

## Important APIs/Data Structures
- `AST_MATCHER_P`
- `StrCat`
- `StrCatAppendCheck::check`
- `absl::StrCat`

Diagnostics and rewrite messages:
- `call to 'absl::StrCat' has no effect`
- `call 'absl::StrAppend' instead of 'absl::StrCat' when appending to a`

Matched names and API spellings:
- `::absl::StrCat`
- `::absl::AlphaNum`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"StrCatAppendCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `::absl::StrCat`, `::absl::AlphaNum`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-str-cat-append` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
