# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnsafeFunctionsCheck.cpp

## Purpose
Implements warnings for unsafe, deprecated, non-reentrant, non-bounds-checking, or user-configured functions and suggests replacements when available.

## Important APIs/data structures
Defines option names, default/additional/custom function categories, `CheckedFunction` parsing/serialization helpers, Annex K replacement logic, rationale lookup, `emitDiag`, preprocessor callback storage, and cached Annex K availability.

## Control flow
Construction parses options. `registerMatchers()` registers `DeclRefExpr` and custom `MemberExpr` matches for default, additional, Annex K, and regex-configured functions. `check()` identifies the matched category, computes availability-sensitive replacement/reason text, and emits a category-specific diagnostic. TU end clears preprocessor/cache state.

## Dependencies
Uses tidy option utilities, matcher utilities, `AnnexKDetection`, `Preprocessor`, LLVM `StringSwitch`, regex name matchers, and clang AST matchers.

## Integration points
The listed CERT module registers this check as `cert-msc24-c` and `cert-msc33-c`; native bugprone registration is outside this subset.

## Risks
Direct decl-ref matching can warn on references as well as calls, custom function config has compact comma/semicolon parsing, Annex K availability depends on PP/lang state, and member-call support is only for custom functions.

## Test/build signals
Tests should cover C11 Annex K available/unavailable modes, default/additional toggles, custom regexes, member expressions, replacement suppression, full custom `>` messages, and cache reset across TUs.
