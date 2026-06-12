# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NewDeleteOverloadsCheck.h

## Purpose
Declares the clang-tidy check that enforces paired new/delete overload declarations.

## Important APIs/Data Structures
`NewDeleteOverloadsCheck` derives from `ClangTidyCheck`, gates to C++, overrides `registerMatchers`, `check`, and `onEndOfTranslationUnit`, and owns a `DenseMap` from `CXXRecordDecl *` to matched `FunctionDecl *` overloads.

## Control Flow
Matches are accumulated during AST traversal and evaluated at translation-unit end so all declarations in a scope are visible.

## Dependencies
Includes clang-tidy base APIs and relies on Clang AST declaration types through the class members.

## Integration Points
Registered in the misc module as `misc-new-delete-overloads`.

## Risks
The map must be considered translation-unit local. Header declarations seen through multiple contexts can affect pairing behavior.

## Test/Build Signals
Build should validate the LLVM container and Clang declaration type dependencies. Tests should confirm delayed diagnostics.
