# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedUsingDeclsCheck.cpp

## Purpose
Implements a C++ check for unused using-declarations in non-header main files.

## Important APIs/Data Structures
`UsingDeclContext` tracks a found `UsingDecl`, its target canonical declarations, removal range, and used flag. `UsingTargetDeclsCache` accelerates whether a used declaration could correspond to any tracked using declaration. Helpers match deduced template specializations and tag declarations.

## Control Flow
`registerMatchers` returns early for header main files, then matches using declarations and many usage forms: template specialization types, deduced template specializations, unresolved lookup calls, template arguments, user-defined literals, tag type locations, declaration references through using shadows, and using types. `check` records eligible using declarations from the main file while skipping macros, class/function scopes, and exported using declarations. Later usage matches call `removeFromFoundDecls` or equivalent logic to mark matching contexts used. `onEndOfTranslationUnit` diagnoses unused contexts and emits removal notes/fix-its, then clears state.

## Dependencies
Uses clang AST matchers, file extension utilities, lexer token search, C++ using/shadow declaration APIs, templates, and LLVM pointer sets.

## Integration Points
Registered as `misc-unused-using-decls`; C++ only and main-file/header aware.

## Risks
Usage tracking is order-dependent and scope-insensitive by design; when a target is used, all using declarations for that target are marked used to avoid incorrect diagnostics. Function-scope using declarations are ignored due to ADL/scope false positives.

## Test/Build Signals
Tests should cover overloaded functions, class templates, function templates, enum constants, user-defined literals, tag declarations, using types, unresolved lookups, headers, macros, exported module using declarations, and fix-it ranges.
