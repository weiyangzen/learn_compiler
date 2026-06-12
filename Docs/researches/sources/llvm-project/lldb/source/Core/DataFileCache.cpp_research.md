# Research: sources/llvm-project/lldb/source/Core/DataFileCache.cpp

## Purpose
`DataFileCache.cpp` implements LLDB's local data-file cache support for module/index data and helper serialization primitives used by cache files. It manages cache pruning policy, cached byte retrieval/writes, cache signature encoding, and compact string table encoding/decoding.

## Important APIs/Data Structures
- `DataFileCache::GetLLDBIndexCachePolicy` builds an `llvm::CachePruningPolicy` from `ModuleList` global `symbols.lldb-index-cache-*` settings.
- `DataFileCache::DataFileCache` sets the cache directory, prunes it, and creates an LLVM `FileCache` callback via `llvm::localCache`.
- `GetCachedData`, `SetCachedData`, `GetCacheFilePath`, and `RemoveCacheFile` expose keyed cache operations.
- `CacheSignature` stores optional `UUID`, module modification time, and object modification time; `Encode`/`Decode` serialize tagged signature records.
- `ConstStringTable` assigns stable offsets to `ConstString` values and serializes a `STAB` string table. `StringTableReader` decodes and reads strings by offset.

## Control Flow
Cache construction prunes first, then configures a callback whose lambda captures cached memory buffers only when `m_take_ownership` is true. `GetCachedData` locks, enables ownership capture, calls the cache callback with task id 1, disables ownership, and returns the captured buffer only when the returned add-stream function is null, meaning the key was already cached. `SetCachedData` locks, asks the cache callback for task id 2, writes bytes through a `CachedFileStream` when the key is not already present, commits, and logs failures. Signature encode/decode uses byte tags terminated by `eSignatureEnd`. String table encode writes `STAB`, a fixup length, an initial empty string, then null-terminated strings.

## Dependencies
The file depends on LLVM cache utilities (`CachePruning`, `FileCache`, `localCache`), LLDB `Module`, `ModuleList`, `ObjectFile`, `FileSystem`, `DataEncoder`, `DataExtractor`, `UUID`, `ConstString`, and module logging.

## Integration Points
Module and symbol indexing code can use `DataFileCache` to persist expensive per-module data. `CacheSignature` is the validity boundary between a module/object file and its cached data, using UUID and timestamps to reject stale cache files. `CoreProperties.td` supplies the user-facing cache pruning knobs consumed by `GetLLDBIndexCachePolicy`.

## Risks
`GetLLDBIndexCachePolicy` uses `llvm::call_once`, so settings are captured once per process despite the comment about pruning based on settings each time a cache object is created. Cache callbacks are protected by `m_mutex`, but ownership transfer relies on `m_take_ownership` and `m_mem_buff_up` state, so future asynchronous callback behavior would need careful review. `CacheSignature::Encode` writes modification times as 32-bit values after reading `time_t`, which can truncate on platforms with wider timestamps. `SetCachedData` returns true after attempting commit even if `commit()` logs an error.

## Test/Build Signals
Tests should exercise cache hit/miss behavior with a temporary local cache, failed cache-directory creation/pruning logging, stale-signature rejection, UUID-only and timestamp-containing signatures, string-table round trips, and cache-file removal. Build coverage requires LLVM support libraries that provide cache pruning and local cache APIs.
