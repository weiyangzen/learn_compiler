# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedAliasDeclsCheck.cpp

## Purpose
Implements detection and removal of unused namespace alias declarations in the main file.

## Important APIs/Data Structures
`FoundDecls` maps alias declarations to a removal `CharSourceRange`. A valid range means still considered unused; an invalid range marks the alias as used.

## Control Flow
`registerMatchers` matches namespace aliases in the main file and all nested name specifiers. `check` records alias declarations with a range through the following semicolon. When a namespace alias appears in a nested name specifier, the map entry is replaced with an invalid range. `onEndOfTranslationUnit` diagnoses remaining valid entries and attaches removal fix-its.

## Dependencies
Uses clang AST matchers, `NestedNameSpecifier`, namespace alias AST APIs, and lexer token search.

## Integration Points
Registered as `misc-unused-alias-decls`; C++11 only.

## Risks
Headers are intentionally ignored. Usage recognition is limited to namespace nested name specifiers and depends on AST traversal seeing uses after declarations.

## Test/Build Signals
Tests should cover used and unused aliases, aliases in headers versus main file, macro aliases, semicolon removal ranges, and C++11 language gating.
