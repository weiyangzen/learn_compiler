# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ConcatNestedNamespacesCheck.cpp

## Purpose
Implements `modernize-concat-nested-namespaces`, converting nested namespace declarations into C++17 concatenated namespace syntax.

## Important APIs/data structures
Uses helper functions for same-file checks and raw source extraction. The `NS` helper type stores chains of `NamespaceDecl` pointers and computes front/back source ranges, replacement ranges, namespace names, and closing comments.

## Control flow
`registerMatchers` matches all namespace declarations. `check` rejects namespaces with braces in different files, anonymous namespaces, attributes, and unsupported inline namespaces. It accumulates nested namespace context in `Namespaces`; when a namespace no longer has a single eligible namespace child, it reports if more than one namespace level was accumulated. `reportDiagnostic` removes earlier namespace openers/closers, replaces the innermost namespace opener with a concatenated declaration, and updates close comments when recognized.

## Dependencies
Depends on AST declarations, AST matchers, `SourceManager`, clang lexer utilities, and `../utils/LexerUtils.h`.

## Integration points
The header gates the check to C++17. Fix-its interact with readability namespace-comment formatting by recognizing single-line close comments.

## Risks
Source-range computation must account for comments between `namespace` and `{`, inline namespace rules differ between C++17 and C++20, and invalid nested inline syntax can otherwise corrupt state.

## Test/build signals
Tests should cover nested named namespaces, inline namespace exclusions and C++20 behavior, attributes, anonymous namespaces, close comments, comments before braces, and multi-file macro/include boundaries.
