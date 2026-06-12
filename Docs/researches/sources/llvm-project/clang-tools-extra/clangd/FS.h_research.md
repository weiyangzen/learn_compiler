# Research: sources/llvm-project/clang-tools-extra/clangd/FS.h

## Purpose
Declares file-system utilities for preamble status caching and path dot-segment normalization.

## Important APIs and Data Structures
`PreambleFileStatusCache` stores `llvm::vfs::Status` entries keyed by canonical absolute paths, excluding the main file. It exposes `update()`, `lookup()`, `getProducingFS()`, and `getConsumingFS()`. `removeDots()` returns normalized path text.

## Control Flow
During preamble build, a producing VFS records statuses for opened/stat'ed files. After a sequence point, consuming VFS instances can answer repeated status calls from the cache while reusing that preamble.

## Dependencies
Uses clangd path aliases, LLVM VFS, `StringMap`, and optional values.

## Integration Points
Improves performance for preamble reuse paths such as code completion and source-location checks that otherwise re-stat preamble files.

## Risks
The cache is not update-thread-safe except under the documented single-writer/sequence-point pattern. Cache validity is tied to preamble reuse and should not be generalized to arbitrary filesystem caching.

## Test and Build Signals
Tests should cover main-file exclusion, canonical path lookup, producing VFS updates from open/status, consuming VFS cache hits and fallbacks, and `removeDots()` normalization.
