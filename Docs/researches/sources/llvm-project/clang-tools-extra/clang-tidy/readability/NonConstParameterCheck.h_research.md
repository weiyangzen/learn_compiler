# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/NonConstParameterCheck.h

## Purpose
Declares `NonConstParameterCheck`, the clang-tidy readability check for pointer parameters that can point to const data.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, overrides matcher registration, checking, end-of-translation-unit processing, and source-spelled traversal. It defines `ParmInfo` with `IsReferenced` and `CanBeConst`, and stores a `DenseMap` from parameter declarations to this state.

## Control Flow
The implementation accumulates parameter state during matcher callbacks and emits diagnostics only from `onEndOfTranslationUnit`.

## Dependencies
Depends on clang-tidy base APIs and LLVM dense map support through the project headers.

## Integration Points
The map is shared mutable state across all matches in a translation unit. Private helpers add parameters, mark references, mark unsafe usages, and emit final diagnostics.

## Risks
State lifecycle is per-check-instance; stale or incomplete state would affect final diagnostics. Source-spelled traversal avoids implicit nodes unless matchers ask for them, which shapes the analysis.

## Test/Build Signals
Build validates override signatures. Tests should verify delayed diagnostics and full redeclaration fix-it insertion.
