# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ReferenceToConstructedTemporaryCheck.h

## Purpose
Declares the C++ check for references extending the lifetime of newly constructed temporary objects.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, overrides `registerMatchers`, `check`, `isLanguageVersionSupported`, and `getCheckTraversalKind`.

## Control Flow
The implementation provides the C++ language gate, uses `TK_AsIs`, registers temporary-lifetime matchers, and emits diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `ReferenceToConstructedTemporaryCheck.cpp` and registered by the readability module.

## Risks
Traversal as-is is required to see materialization nodes that may not be visible in spelled-source traversal.

## Test/Build Signals
Build validates overrides; runtime tests should check temporary materialization cases.
