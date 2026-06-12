# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UndelegatedConstructorCheck.cpp

## Purpose
Implements detection of constructor bodies that create temporary objects of the same class or a base class instead of using delegating/base initialization.

## Important APIs/data structures
Defines matchers `ignoringTemporaryExpr` and `baseOfBoundNode` to peel temporary wrappers and relate constructed types to the current constructor's class.

## Control flow
`registerMatchers()` looks inside constructor compound bodies for construct expressions targeting the current class or its bases, excluding template instantiations. `check()` reports the temporary construction site.

## Dependencies
Uses AST matchers, constructor declarations, temporary-expression AST nodes, and C++11 language support from the header.

## Integration points
Implements the `UndelegatedConstructorCheck` header; registration is external to this file subset.

## Risks
The matcher intentionally handles common temporary wrappers but may miss uncommon syntactic forms; template instantiations are skipped to avoid duplicate diagnostics.

## Test/build signals
Tests should cover same-class temporaries, base-class temporaries, functional casts, bind temporaries, expression-with-cleanups, real delegating constructors, and templates.
