# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/GlobListTest.cpp

## Purpose

This file tests clang-tidy glob-list filtering. It verifies inclusion and exclusion patterns, last-match-wins priority, whitespace handling, complex special-character patterns, and newline-separated patterns for both uncached and cached implementations.

## Important APIs and Data Structures

- `GlobList` and `CachedGlobList` are tested through a typed GoogleTest fixture.
- `TypeParam Filter("pattern-list")` constructs the implementation under test.
- `Filter.contains(StringRef)` is the primary API checked by all cases.
- `GlobListTypes` instantiates the suite for both implementations.

## Control Flow

Each typed test constructs a filter string and asserts `contains` results for representative input strings. The suite covers empty filters, all-negative filters, wildcard filters, simple single and multiple patterns, priority ordering between positive and negative patterns, leading whitespace, complex comma/CR/LF/spaces combinations, and newline separators.

## Dependencies

The file includes `GlobList.h` and GoogleTest. It depends only on clang-tidy's glob-list implementation and typed-test support.

## Integration Points

Glob lists are used by clang-tidy check selection and related configuration filtering. These tests therefore protect the pattern semantics consumed by option parsing and enabled-check logic.

## Risks

Changing wildcard syntax, separator parsing, or priority semantics will affect user configuration behavior. Because both cached and uncached implementations share the same typed tests, divergence between them should be caught.

## Test and Build Signals

The `TYPED_TEST` cases build into `ClangTidyTests`. Passing tests signal that `GlobList` and `CachedGlobList` implement identical expected matching semantics.
