# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/IncludeSorter.h

## Purpose
`IncludeSorter.h` declares the per-file include sorting helper used to place new include directives in a style-aware order.

## Important APIs/data structures
- `IncludeStyle` enumerates LLVM, Google, and Google Objective-C include conventions.
- `IncludeKinds` defines the sort buckets from main-TU includes through generated includes.
- `IncludeSorter` stores source ranges, include-location maps, and include buckets.
- `addInclude()` records existing includes, and `createIncludeInsertion()` creates a sorted insertion fix-it.
- `OptionEnumMapping<IncludeStyle>` exposes string option parsing.

## Control flow
The object is initialized with a source manager, file ID, filename, and style. Existing include directives are fed in before insertion requests are made.

## Dependencies
The header depends on `ClangTidyCheck` for option mapping and diagnostic types, LLVM containers, strings, and `std::optional`.

## Integration points
It is normally owned by `IncludeInserter`, not used directly by checks. Its enum mapping participates in clang-tidy option serialization.

## Risks
The sorting model assumes one file context and a fixed include style. Callers must provide include directives in source order for bucket order and duplicate range handling to be meaningful.

## Test/build signals
Compilation validates enum mapping and API types. Behavior is best tested through `IncludeInserter` and checks that generate include insertions.
