# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/NamespaceAliaser.h

## Purpose
`NamespaceAliaser.h` declares a clang-tidy utility for adding function-local namespace aliases and retrieving the alias chosen for later rewrites.

## Important APIs/data structures
- `NamespaceAliaser` stores a `SourceManager` reference and per-function `AddedAliases`.
- `createAlias()` takes an AST context, nearby statement, namespace, and abbreviation candidates.
- `getNamespaceName()` returns the alias name if one is available.

## Control flow
Consumers instantiate the helper with a source manager, request aliases around matched statements, and use the recorded alias state to shorten later replacement text.

## Dependencies
It depends on Clang AST context, statements, diagnostics, source management, and LLVM dense/string maps.

## Integration points
The helper is suitable for checks that repeatedly insert the same namespace-qualified construct inside a function and want one alias declaration plus shorter local uses.

## Risks
The state is per helper instance and keyed by `FunctionDecl *`, so it is intended for one translation-unit analysis run. Callers should not assume aliases exist unless `createAlias()` succeeded or found one.

## Test/build signals
Compilation validates source-manager and fix-it types. Behavioral tests should inspect alias insertion location and `getNamespaceName()` return values.
