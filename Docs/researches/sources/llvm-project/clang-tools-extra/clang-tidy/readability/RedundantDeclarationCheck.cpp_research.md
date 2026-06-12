# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantDeclarationCheck.cpp

## Purpose
Implements detection of repeated declarations of variables and functions where a previous declaration already exists.

## Important APIs/Data Structures
Defines matcher `doesDeclarationForceExternallyVisibleDefinition` around `FunctionDecl::doesDeclarationForceExternallyVisibleDefinition`. Uses `NamedDecl::getPreviousDecl`, `LinkageSpecDecl`, `VarDecl`, source manager file checks, and lexer end locations. Option: `IgnoreMacros`.

## Control Flow
`registerMatchers` binds non-definition variable declarations and function declarations that are not definitions, defaulted functions, externally visible forced declarations, or friends. `check` validates previous declaration location, macro settings, friend parents, different-header status, and multi-variable declarations before diagnosing. Fix-its are emitted only when safe to remove a single declaration in the same file.

## Dependencies
Uses clang AST context, match finders, lexer utilities, and source manager APIs.

## Integration Points
Registered as `readability-redundant-declaration`. Emits a note at the previous declaration.

## Risks
Header/source separation and `extern "C"` handling are delicate. Multi-variable declarations intentionally suppress fix-its to avoid removing sibling declarations.

## Test/Build Signals
Tests should cover functions, globals, extern linkage specs, repeated declarations in different headers, friend declarations, macros, and multi-variable declarations.
