# Research: sources/llvm-project/clang-tools-extra/clangd/support/FileCache.cpp

## Purpose

Implements revalidating, thread-safe file content cache behavior for clangd configuration-like data.

## Important APIs and Data Structures

`FileCache::FileCache()`, `FileCache::read()`, sentinels `CacheDiskMismatch` and `FileNotFound`, and callbacks `Parse`/`Read` are the important pieces.

## Control Flow

`read()` locks the cache, returns recent values without I/O when allowed, stats the absolute path, parses missing-file state or changed content, updates mtime/size keys, and always invokes the reader callback under the lock.

## Dependencies

Depends on `ThreadsafeFS`, LLVM filesystem status/buffer APIs, scope exits, mutexes, and optional string refs.

## Integration Points

Used by higher-level caches for configuration or compilation database data that should be live but not reread on every request.

## Risks

mtime/size validation can miss same-size same-mtime updates, invalid data handling is delegated to subclasses, and callbacks run under the cache lock.

## Test and Build Signals

Signals are unit tests for fresh-time throttling, missing files, changed files, unreadable files, and concurrent reads.
