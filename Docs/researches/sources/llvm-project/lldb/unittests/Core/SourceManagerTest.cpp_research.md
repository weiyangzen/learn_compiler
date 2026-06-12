# Research: sources/llvm-project/lldb/unittests/Core/SourceManagerTest.cpp

## Purpose
This test verifies `SourceManager::SourceFileCache` lookup behavior, including unresolved and tilde-resolved paths.

## Important APIs/data structures
It uses `SourceManager::SourceFileCache`, `SourceManager::File`, `SupportFile`, `FileSpec`, `FileSystem`, and `MockTildeExpressionResolver`.

## Control flow
The fixture initializes `FileSystem` with a mock tilde resolver mapping `~Jonas`-style user data to `/jonas`. Tests add a cached source file and check lookup by the same filename, lookup miss for a different filename, and lookup of a file inserted under unresolved `~/foo` while the stored file object uses the resolved `/jonas/foo` path. Both unresolved and resolved queries are expected to find the same cached file.

## Dependencies
The file depends on LLDB source manager, filesystem, support-file utilities, testing mock resolver, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects source-file caching used when debugger source display resolves file paths.

## Risks
The tilde-resolution test depends on mock resolver behavior matching `SourceManager::GetFile` resolution expectations. It exercises cache lookup, not file contents or disk I/O.

## Test/build signals
Passing confirms cache hits, misses, and resolved/unresolved path equivalence for source files.
