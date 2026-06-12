# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/StringFindStartswithCheck.cpp

## Purpose
replaces string `find` or `rfind` comparisons against zero with `absl::StartsWith`.

## Important APIs/Data Structures
- `StringFindStartswithCheck::StringFindStartswithCheck`
- `StringFindStartswithCheck::registerMatchers`
- `StringFindStartswithCheck::check`
- `StringFindStartswithCheck::registerPPCallbacks`
- `StringFindStartswithCheck::storeOptions`
- `StringLikeClasses`
- `IncludeStyle`
- `AbseilStringsMatchHeader`

Diagnostics and rewrite messages:
- `use %select{absl::StartsWith|!absl::StartsWith}0`

Matched names and API spellings:
- `find`
- `rfind`

## Control Flow
The check registers preprocessor callbacks, records preprocessing events such as include directives or macro names, then emits diagnostics once enough source-manager context is available.

## Dependencies
Direct includes: `"StringFindStartswithCheck.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Lexer.h"`, `"clang/Lex/Preprocessor.h"`. Matched API spellings include `find`, `rfind`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-string-find-startswith` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`. Option tests should cover default and non-default configuration serialization.
