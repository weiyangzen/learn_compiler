# Research: sources/llvm-project/clang-tools-extra/clangd/FS.cpp

## Purpose
Implements preamble file-status caching VFS wrappers and dot-segment path normalization.

## Important APIs and Data Structures
`PreambleFileStatusCache` canonicalizes the main-file path in its constructor. `CollectFS` records statuses on `openFileForRead()` and `status()`. `CacheVFS` first queries the cache on `status()`, then delegates to the underlying FS.

## Control Flow
`update()` makes a path absolute, removes dots, skips the main file, and inserts the latest `Status`. `lookup()` normalizes the requested path and returns a copy of the cached status with the requested name. Producing and consuming wrappers are created around caller-supplied VFS instances.

## Dependencies
Uses LLVM path utilities, VFS proxy filesystem, status objects, and clangd path helpers.

## Integration Points
Used around preamble builds and reuse sites to reduce redundant filesystem status calls for files captured in the preamble.

## Risks
`makeAbsolute()` failure silently prevents caching. Only existing-file statuses are cached. Returned `Status` names are rewritten to the requested path, so callers relying on original status names should be aware.

## Test and Build Signals
Tests should verify status-name rewriting, latest-status replacement, no caching for the main file, and fallback behavior for paths not present in the cache.
