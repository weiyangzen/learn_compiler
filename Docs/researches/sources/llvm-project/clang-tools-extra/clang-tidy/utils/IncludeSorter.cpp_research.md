# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/IncludeSorter.cpp

## Purpose
`IncludeSorter.cpp` implements per-file include classification and insertion placement for clang-tidy include fix-its.

## Important APIs/data structures
- `makeCanonicalName()` strips file suffixes and test/category suffixes according to LLVM, Google, or Google Objective-C style.
- `determineIncludeKind()` classifies includes as main-TU, C system, C++ system, non-system, generated, or invalid.
- `IncludeLocations` stores source ranges for each included file, including duplicates.
- `IncludeBucket` stores unique include names by sort bucket.
- `OptionEnumMapping<IncludeStyle>` maps option strings `llvm`, `google`, and `google-objc`.

## Control flow
`addInclude()` computes the directive range through the end of line, records all source ranges, and adds the first occurrence to the appropriate bucket. `createIncludeInsertion()` builds `#include` or Objective-C `#import` text, handles empty files, suppresses already-present headers, inserts into the same bucket alphabetically, or creates a new blank-line-separated bucket before or after nearby buckets.

## Dependencies
The implementation depends on `SourceManager`, `Lexer`, LLVM string utilities, and `FixItHint`. It is driven by `IncludeInserter`.

## Integration points
`IncludeInserter` creates one sorter per file and delegates all placement decisions. Checks indirectly use this through include insertion fix-its and the `IncludeStyle` clang-tidy option.

## Risks
Canonical-main-include detection is heuristic and style-dependent, especially for Objective-C categories and Google `public`/`internal` paths. Empty-file insertion has a FIXME for file comments and header guards. Duplicate includes are recorded but only the first unique header participates in ordering.

## Test/build signals
Tests should cover all include styles, main header detection, system vs C++ system buckets, generated Objective-C headers, duplicates, empty files, and ordering around new include groups. Build coverage comes through clang-tidy utils.
