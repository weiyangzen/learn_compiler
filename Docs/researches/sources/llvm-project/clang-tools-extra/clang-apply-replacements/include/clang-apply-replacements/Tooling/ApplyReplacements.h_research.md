# Research: sources/llvm-project/clang-tools-extra/clang-apply-replacements/include/clang-apply-replacements/Tooling/ApplyReplacements.h

## Purpose
This header declares the public API for collecting, deduplicating, conflict-checking, applying, and deleting Clang replacement descriptions.

## Important APIs/data structures
It defines aliases `TUReplacements`, `TUReplacementFiles`, `TUDiagnostics`, and `FileToChangesMap`. It declares specialized `collectReplacementsFromDirectory`, `mergeAndDeduplicate`, `applyChanges`, and `deleteReplacementFiles`.

## Control flow
The header deletes the unspecialized `collectReplacementsFromDirectory` template and exposes only specializations for translation-unit replacements and diagnostics.

## Dependencies
It depends on Clang tooling diagnostics/refactoring/atomic change types, `DiagnosticsEngine`, LLVM containers, and standard strings/vectors.

## Integration points
The command-line tool and library implementation use this header as their contract.

## Risks
The API groups changes by `FileEntryRef`, tying callers to a live `SourceManager` and file manager context. The deleted template prevents accidental unsupported translation-unit types.

## Test/build signals
Compilation of the library and tool verifies declarations match implementations.
