# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/IncludeInserter.h

## Purpose
`IncludeInserter.h` declares the clang-tidy utility that turns requested headers into correctly placed include insertion fix-its.

## Important APIs/data structures
- `IncludeInserter` owns `IncludeSorterByFile`, `InsertedHeaders`, a `SourceManager` pointer, style, and self-contained diagnostic mode.
- Constructor takes an `IncludeSorter::IncludeStyle` and `SelfContainedDiags`.
- Public methods register with the preprocessor and create file-specific or main-file include insertions.
- `getStyle()` exposes the configured include style for option storage.

## Control flow
Consumers construct the inserter, register it with the active `Preprocessor`, and then request insertions during `check()`. The implementation lazily creates one `IncludeSorter` per touched file.

## Dependencies
It depends on `IncludeSorter`, `Diagnostic` fix-it types, `Preprocessor`, LLVM dense maps/string sets, and `FileID` source management.

## Integration points
This header is embedded in base checks such as range conversion and transformer-based checks. The documented example shows the expected clang-tidy check lifecycle.

## Risks
The class is stateful per preprocessor run. Missing registration, stale state across translation units, or incorrect include style options affect generated locations.

## Test/build signals
Compilation checks integration with clang-tidy APIs. Tests should run full clang-tidy checks because include collection depends on preprocessor callbacks.
