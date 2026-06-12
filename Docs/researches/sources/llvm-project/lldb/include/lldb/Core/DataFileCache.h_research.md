# Research: sources/llvm-project/lldb/include/lldb/Core/DataFileCache.h

## Purpose
Declares LLDB's file-backed cache helpers for data such as index caches. It wraps LLVM cache primitives and provides signatures and string-table utilities for cache validation and compact encoding.

## Important APIs/Data Structures
`DataFileCache` stores an LLVM file-cache callback, cache directory, mutex, memory buffer, and ownership flag. APIs include constructor, default LLDB index-cache policy, `GetCachedData`, `SetCachedData`, and `RemoveCacheFile`. `CacheSignature` stores optional UUID, modification time, and object modification time with encode/decode and equality. `ConstStringTable` builds encoded string tables, and `StringTableReader` decodes/reads them.

## Control Flow
Clients compute a unique key and optional signature, attempt cache lookup, validate decoded signatures, and either consume cached bytes or write new bytes. String-table helpers compact repeated `ConstString` values into cache payloads.

## Dependencies
Depends on `FileSpec`, `Status`, `UUID`, `Module`, `ObjectFile`, `DataEncoder`, `DataExtractor`, LLVM cache pruning/caching, memory buffers, dense maps, mutexes, and optional values.

## Integration Points
Used by LLDB index/debug-info cache producers and consumers. Cache policy is controlled by LLDB index-cache settings, and signatures connect cache files to object/module identity.

## Risks
Cache validity depends on UUID availability; modification times alone are intentionally insufficient. Concurrent access needs the cache mutex, and stale cache files should be removed when signatures mismatch.

## Test/Build Signals
Index-cache tests, cache pruning tests, signature encode/decode tests, stale-cache invalidation tests, and string-table round-trip tests are relevant.
