# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecCheck.cpp

## Purpose
provides shared Android close-on-exec matcher, diagnostic, and fix-it helpers.

## Important APIs/Data Structures
- `buildFixMsgForStringFlag`
- `CloexecCheck::registerMatchersImpl`
- `CloexecCheck::insertMacroFlag`
- `CloexecCheck::replaceFunc`
- `CloexecCheck::insertStringFlag`
- `CloexecCheck::getSpellingArg`

Diagnostics and rewrite messages:
- `%0 should use %1 where possible`
- `use %0 mode '%1' to set O_CLOEXEC`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecCheck.h"`, `"../utils/ASTUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
