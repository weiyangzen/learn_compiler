# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MisleadingIndentationCheck.h

## Purpose
Declares `MisleadingIndentationCheck`, the readability check for suspicious indentation around dangling `else` and missing braces.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, overrides matcher registration, checking, and source-spelled traversal, and declares private `danglingElseCheck` and `missingBracesCheck` helpers.

## Control Flow
The implementation binds `IfStmt` and `CompoundStmt` nodes, then dispatches to the private helpers from `check`.

## Dependencies
Depends on clang-tidy base APIs and clang source/AST types.

## Integration Points
The helper signatures make source-manager and language-options data explicit, which supports line/column and token-based indentation checks.

## Risks
The check’s reliability depends on consistent indentation conventions and written source locations. It intentionally has no fix-it interface in this declaration.

## Test/Build Signals
Build validates override signatures. Tests should verify source-spelled traversal and both helper paths.
