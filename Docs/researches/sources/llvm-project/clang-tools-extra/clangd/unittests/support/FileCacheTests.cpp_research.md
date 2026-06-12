# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/FileCacheTests.cpp

## Purpose
This file tests `config::FileCache` invalidation. It verifies when cached parsed file contents are reused and when filesystem changes force reparsing.

## Important APIs/data structures
`TestCache` derives from `FileCache`, wraps a `MockFS`, and exposes `setContents` plus `get(FreshTime)`. Matchers `Parsed` and `Cached` distinguish whether the parse callback ran and what value was returned.

## Control flow
The single test sets initial contents, reads with a stale-allowed timestamp, reads again to hit the cache, advances the freshness requirement to trigger stat-based validation, changes file size, deletes the file, and restores contents matching prior stat characteristics. Each step asserts whether cached or reparsed data is used.

## Dependencies
It depends on `support/FileCache.h`, `TestFS.h`, chrono timestamps, optionals, pairs, and gtest/gmock.

## Integration points
`FileCache` is used by clangd configuration loading and other file-backed state that should avoid unnecessary reparsing while still observing fresh-enough filesystem changes.

## Risks
Incorrect invalidation can leave stale configuration in place, over-read files, or miss deletion/recreation events. The test also highlights that freshness time and file stat data interact, so regressions may appear only under specific timing conditions.

## Test/build signals
Passing the unit test indicates the cache correctly distinguishes time-based reuse, stat-based reuse, size changes, missing files, and reappearing files.
