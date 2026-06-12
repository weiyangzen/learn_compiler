# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ArgumentCommentCheck.cpp

## Purpose
validates and optionally inserts `/*parameter=*/` argument comments.

## Important APIs/Data Structures
- `InitListKind`
- `AST_MATCHER`
- `ArgumentCommentCheck::ArgumentCommentCheck`
- `ArgumentCommentCheck::storeOptions`
- `ArgumentCommentCheck::registerMatchers`
- `getCommentsBeforeLoc`
- `isLikelyTypo`
- `llvm::all_of`
- `sameName`
- `looksLikeExpectMethod`
- `areMockAndExpectMethods`
- `M`
- `method`
- `getInitListKind`

Diagnostics and rewrite messages:
- `argument name '%0' in comment does not`
- `%0 declared here`
- `actual callee (%0) is declared here`
- `argument comment missing for %select{literal argument|`

Matched names and API spellings:
- `NewCallback`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"ArgumentCommentCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`, `"clang/Lex/Token.h"`, `"../utils/LexerUtils.h"`. Matched API spellings include `NewCallback`.

## Integration Points
Compiled into the `bugprone` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings; template instantiations can duplicate diagnostics or hide dependent semantics; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `bugprone-argument-comment` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`. Option tests should cover default and non-default configuration serialization.
