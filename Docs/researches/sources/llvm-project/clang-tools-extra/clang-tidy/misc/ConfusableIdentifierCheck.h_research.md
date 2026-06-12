# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.h

## Purpose
Declares the misc clang-tidy check that detects visually confusable identifiers.

## Important APIs/Data Structures
`ConfusableIdentifierCheck` derives from `ClangTidyCheck`, declares a constructor/destructor, matcher registration, per-match handling, end-of-translation-unit analysis, `TK_IgnoreUnlessSpelledInSource`, private `addDeclToCheck`, and the `NameToDecls` map from identifiers to declaration/parent pairs.

## Control Flow
The class accumulates declarations during AST traversal and performs the expensive conflict analysis only in `onEndOfTranslationUnit`.

## Dependencies
Depends on `../ClangTidyCheck.h` and `llvm/ADT/DenseMap.h`; other AST container types are available via Clang headers included through the base.

## Integration Points
Integrated into the misc clang-tidy module and paired with generated Unicode confusable data from the CMake table generator.

## Risks
State is translation-unit scoped and must be cleared after analysis, which the implementation does. Traversal kind avoids implicit declarations that could produce noisy or duplicate reports.

## Test/Build Signals
Build signal is misc module compilation after `Confusables.inc` exists. Tests should verify accumulation across a whole translation unit, not just immediate matcher diagnostics.
