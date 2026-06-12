# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantInlineSpecifierCheck.cpp

## Purpose
Implements detection of redundant `inline` specifiers on functions, function templates, and C++17 variables that are implicitly inline or internally linked in strict mode.

## Important APIs/Data Structures
Defines polymorphic matchers `isInlineSpecified` and `isInternalLinkage`. Helper `getInlineTokenLocation` scans raw tokens to find the written `inline` keyword. `handleMatchedDecl` emits common diagnostics and removal fix-its.

## Control Flow
`registerMatchers` matches inline constexpr/deleted/defaulted/in-record functions, strict-mode internal-linkage functions/templates, and C++17 inline variables meeting implicit-inline conditions. `check` dispatches among bound function, variable, and function-template declarations and removes the located `inline` token.

## Dependencies
Uses AST declaration APIs, AST matchers, diagnostics, source manager, lexer token utilities, and local lexer helpers.

## Integration Points
Registered as `readability-redundant-inline-specifier`; `StrictMode` is declared and initialized in the header.

## Risks
Token scanning must distinguish raw identifiers and skip comments. Macro ranges are skipped by returning invalid locations. Strict mode broadens matches for internal linkage and templates, increasing false-positive risk if linkage rules change.

## Test/Build Signals
Tests should cover constexpr, deleted/defaulted, member definitions, anonymous namespace/static strict mode, C++17 variables, templates, comments before tokens, and macro-origin declarations.
