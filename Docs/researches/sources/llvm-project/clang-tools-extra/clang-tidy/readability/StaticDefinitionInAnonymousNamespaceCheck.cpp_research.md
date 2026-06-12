# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StaticDefinitionInAnonymousNamespaceCheck.cpp

## Purpose
Implements detection of `static` function or variable definitions inside anonymous namespaces, where anonymous namespace linkage already provides internal linkage.

## Important APIs/Data Structures
Matches `NamedDecl` nodes for static function and variable definitions in anonymous namespaces. Uses raw lexer token scanning to find and remove the written `static` token.

## Control Flow
`registerMatchers` binds definitions with static storage class inside anonymous namespaces. `check` skips macros and non-namespace declaration contexts, emits a diagnostic, scans tokens from declaration start to end, and removes the first token whose source text is `static`.

## Dependencies
Uses AST match finder, lexer raw token access, source text extraction, and diagnostics.

## Integration Points
Registered as `readability-static-definition-in-anonymous-namespace`.

## Risks
Token scanning assumes the first written `static` in the declaration range is the storage-class specifier. Function-scope statics are intentionally skipped.

## Test/Build Signals
Tests should cover functions, variables, anonymous namespace scope, function-local statics, macros, and declarations with comments/attributes before `static`.
