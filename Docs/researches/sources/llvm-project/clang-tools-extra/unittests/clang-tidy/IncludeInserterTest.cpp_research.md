# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/IncludeInserterTest.cpp

## Purpose
This file tests `utils::IncludeInserter`, the clang-tidy helper that creates include insertion fix-its in sorted locations. It covers Google include style, Objective-C include style, system vs non-system headers, duplicate suppression, invalid header names, and self-contained diagnostic behavior.

## Important APIs/data structures
- `IncludeInserterCheckBase` derives from `ClangTidyCheck`, registers preprocessor callbacks with `IncludeInserter::registerPreprocessor`, matches `declStmt`, and emits include insertion fix-its from `createMainFileIncludeInsertion`.
- Derived test checks return specific header lists: quoted headers, C system headers, C++ system headers, duplicate headers, invalid spellings, and Objective-C category/generated headers.
- The local `runCheckOnCode` template provides virtual files for main-file headers, Objective-C categories, generated `.proto.h`, and fake system headers.

## Control flow
- A matched declaration statement triggers a diagnostic; every requested header is converted into a fix-it.
- Tests feed source snippets with different include blocks and compare the rewritten source.
- Cases exercise insertion after the main-file include, before/between/after include groups, no existing include block, duplicates with wrong category, and Objective-C-specific ordering.
- The whole file is disabled on `_WIN32` because virtual file path canonicalization differs there.

## Dependencies
- Depends on `../clang-tidy/utils/IncludeInserter.h`, clang preprocessor/frontend headers, the clang-tidy test harness, and GoogleTest.
- Depends on include-sorting style enums from `utils::IncludeSorter`.

## Integration points
- Tests the boundary between PP callback collection of existing includes and diagnostic-time fix-it generation.
- Provides helper-style unit coverage for checks that rely on `IncludeInserter` rather than testing a concrete production check.
- Objective-C cases connect include insertion to source filename conventions and category/generated-header grouping.

## Risks
- Path canonicalization is known fragile on Windows, hence the platform guard.
- Include grouping and sorting rules are whitespace-sensitive; changes to sorter policy require broad expectation updates.
- Invalid header handling must avoid producing malformed fix-its while still applying valid insertions from the same diagnostic.

## Test/build signals
- Build signal: compiles only on non-Windows platforms due to the explicit guard.
- Runtime signal: each GoogleTest compares exact fixed source, demonstrating stable include ordering and deduplication.
