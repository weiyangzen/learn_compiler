# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CanonicalIncludesTests.cpp

## Purpose
`CanonicalIncludesTests.cpp` verifies canonical include mapping for standard-library implementation headers.

## Important APIs/Data Structures
The file exercises `CanonicalIncludes::addSystemHeadersMapping()` and `CanonicalIncludes::mapHeader()`. The local `addFile()` helper adds an empty file to an `llvm::vfs::InMemoryFileSystem`, asks `FileManager` for a `FileEntryRef`, and asserts the lookup succeeds.

## Control Flow
`TEST(CanonicalIncludesTest, SystemHeaderMap)` creates an in-memory filesystem and file manager, enables C++ language options, registers system header mappings, adds `bits/stl_vector.h`, and asserts that mapping returns `<vector>`.

## Dependencies
The test depends on `index/CanonicalIncludes.h`, Clang `FileEntry`, `FileManager`, filesystem and language options, LLVM intrusive refs, virtual filesystem, error testing helpers, and gTest.

## Integration Points
Canonical include mapping feeds clangd include insertion, completion, and symbol presentation logic by replacing implementation-detail headers with user-facing public headers.

## Risks
The standard-library map expects forward-slash paths; the test notes a Windows mismatch risk. Changes in standard library header maps or path normalization can affect expected canonical output.

## Test/Build Signals
The file is built into `ClangdTests`. Passing signal is `CanonicalIncludesTest.SystemHeaderMap` resolving `bits/stl_vector.h` to `<vector>` with a successful in-memory file lookup.
