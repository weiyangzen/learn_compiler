# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FSTests.cpp

## Purpose
This file tests `PreambleFileStatusCache`, clangd's cache for file status metadata observed while building preambles. It verifies that preamble dependency statuses can be recorded and later reused through a consuming virtual filesystem, while the main file itself is excluded.

## Important APIs/Data Structures
- `buildTestFS()`: creates an in-memory test filesystem from a `StringMap`.
- `PreambleFileStatusCache`: wraps producer and consumer filesystems and stores `llvm::vfs::Status` by path.
- `getProducingFS()` and `getConsumingFS()`: expose VFS views used during preamble build and later reuse.
- `llvm::vfs::Status`: cached metadata including name, unique ID, size, type, and permissions.
- `testPath()`: normalizes test paths into the unittest URI/path root.

## Control Flow
The single test creates files `x`, `y`, and `main`, builds a producing filesystem, then reads/statuses those paths. It checks that `x` and `y` are cached while `main` is not. It then manually inserts a fake status for logical path `real`, creates a consuming filesystem, checks that the fake status name is not addressable directly, and verifies that requests for `real` and `temp/../real` return cached metadata with the requested path spelling but the cached unique ID.

## Dependencies
The file includes `FS.h`, `TestFS.h`, and GTest/GMock. It depends on LLVM's virtual filesystem status semantics through `FS.h` and uses no Clang AST or index functionality.

## Integration Points
The cache is part of clangd preamble reuse. It lets later operations answer status queries for preamble files consistently even if the underlying filesystem changes, while avoiding stale main-file status because the main file is edited frequently and supplied separately.

## Risks
Path normalization is subtle: equivalent paths should hit the same cache entry but preserve the requested path in the returned status. Caching the main file would risk stale editor contents. Incorrect status reuse can invalidate preamble assumptions or cause unnecessary rebuilds.

## Test/Build Signals
The `FSTests.PreambleStatusCache` unit test is the main signal. It exercises producer capture, consumer replay, main-file exclusion, and normalized lookup behavior.
