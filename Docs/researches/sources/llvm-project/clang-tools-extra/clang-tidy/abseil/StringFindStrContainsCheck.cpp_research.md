# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/StringFindStrContainsCheck.cpp

## Purpose
replaces string `find` comparisons against `npos` with `absl::StrContains` transformer rewrites.

## Important APIs/Data Structures
- `AST_MATCHER`
- `makeRewriteRule`
- `StringFindStrContainsCheck::StringFindStrContainsCheck`
- `StringFindStrContainsCheck::isLanguageVersionSupported`
- `StringFindStrContainsCheck::storeOptions`
- `StringLikeClasses`
- `AbseilStringsMatchHeader`

Diagnostics and rewrite messages:
- `use !absl::StrContains instead of find() == npos`

Matched names and API spellings:
- `npos`
- `find`

## Control Flow
Construction builds a transformer rewrite rule from configured options. The transformer framework performs matching and applies the first matching edit, while this file contributes option parsing, rule construction, include insertion, and language-version gating.

## Dependencies
Direct includes: `"StringFindStrContainsCheck.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Tooling/Transformer/RewriteRule.h"`, `"clang/Tooling/Transformer/Stencil.h"`. Matched API spellings include `npos`, `find`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-string-find-str-contains` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`. Option tests should cover default and non-default configuration serialization.
