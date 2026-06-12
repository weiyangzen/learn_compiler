# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidVariadicFunctionsCheck.cpp

## Purpose
Implements `modernize-avoid-variadic-functions`, warning on definitions of C-style variadic functions in C++.

## Important APIs/data structures
Uses a single AST matcher: `functionDecl(isDefinition(), isVariadic(), unless(isExternC()))`, bound as `func`.

## Control flow
`registerMatchers` registers the matcher. `check` retrieves the `FunctionDecl` and emits a diagnostic recommending function parameter packs or currying.

## Dependencies
Depends on clang AST matchers and function declaration properties.

## Integration points
The header gates the check to C++ mode. No fix-it is provided because a safe replacement depends on API design.

## Risks
The matcher intentionally excludes extern C functions so C ABI entry points are not flagged. It only checks definitions, not declarations.

## Test/build signals
Tests should include variadic definitions, declarations without definitions, extern C suppression, and C++ language gating.
