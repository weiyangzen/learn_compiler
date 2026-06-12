# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/IncludeInserter.cpp

## Purpose
`IncludeInserter.cpp` implements a helper that records existing include directives and creates sorted include insertion fix-its for clang-tidy diagnostics.

## Important APIs/data structures
- `IncludeInserterCallback` is a `PPCallbacks` subclass that forwards `InclusionDirective` events.
- `IncludeInserter::registerPreprocessor()` stores the source manager, clears prior state, and installs callbacks.
- `IncludeSorterByFile` maps `FileID` to per-file `IncludeSorter` instances.
- `InsertedHeaders` suppresses duplicate insertions unless diagnostics are self-contained.

## Control flow
Preprocessor callbacks collect each include's name, delimiter style, hash location, and token end. When a check asks for an insertion, `createIncludeInsertion()` parses optional angle brackets, de-duplicates requested headers, creates or finds the file sorter, and delegates placement to `IncludeSorter`.

## Dependencies
The implementation depends on `PPCallbacks`, `Preprocessor`, `Token`, `SourceManager`, `FileID`, and `IncludeSorter`.

## Integration points
Checks call `registerPreprocessor()` in `registerPPCallbacks()` and later attach the optional fix-it returned by `createMainFileIncludeInsertion()` or `createIncludeInsertion()`. `UseRangesCheck` and `TransformerClangTidyCheck` use this utility for adding required headers.

## Risks
The helper asserts if used before preprocessor registration. Header spelling with mismatched angle brackets is rejected. Self-contained diagnostics mode intentionally disables cross-diagnostic duplicate suppression, so consumers may see repeated insertions when diagnostics are applied independently.

## Test/build signals
Tests should verify duplicate suppression, angle-bracket parsing, main-file insertion, per-file insertion, callback re-registration clearing state, and operation with self-contained diagnostics. Build coverage comes from clang-tidy utility consumers.
