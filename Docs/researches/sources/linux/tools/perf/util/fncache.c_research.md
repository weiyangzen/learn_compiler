# Research: sources/linux/tools/perf/util/fncache.c

## Purpose
`fncache.c` implements a process-global cache for file readability checks. It avoids repeated `access(name, R_OK)` calls for file names whose availability is queried many times.

## Important APIs and Data Structures
- `file_available(const char *name)` is the public API.
- Static `struct hashmap *fncache` stores duplicated file-name keys and boolean availability values.
- `fncache__hash` and `fncache__equal` adapt C strings to the generic hashmap.
- `fncache__get` initializes the global cache once with `pthread_once`.
- `lookup_fncache` and `update_fncache` read and write cached values.

## Control Flow
`file_available` first checks the hashmap. If a cached result exists, it returns that boolean. Otherwise it calls `access(name, R_OK)`, stores the result under a duplicated key, and returns it. Initialization occurs lazily on the first lookup.

## Dependencies
The file depends on pthread one-time initialization, libc allocation/string/access calls, Linux compiler annotations, `fncache.h`, and the local generic `hashmap`.

## Integration Points
Callers that need repeated existence/readability checks can include `fncache.h` and call `file_available`. The implementation reuses `hashmap.c` rather than introducing a specialized table.

## Risks
The comment explicitly says there is no LRU; the cache grows without eviction and is only safe when the name set is bounded elsewhere. The hashmap implementation is non-thread-safe; `pthread_once` protects initialization only, not concurrent lookup/update operations. Results can become stale if files are created, removed, or permissions change after caching.

## Test and Build Signals
Tests should check first-hit and cached-hit behavior for readable and unreadable files. Threaded tests would expose that only initialization is synchronized. Build requires pthread support where this object is linked.
