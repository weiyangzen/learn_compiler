# Research: sources/linux/drivers/s390/char/hmcdrv_cache.c

## Purpose
`hmcdrv_cache.c` provides a small read-side cache for HMC drive FTP operations. It caches file identity, file size, and optionally a window of file or directory content to reduce repeated backend transfers for `get`, `dir`, and `nls` requests.

## Important APIs/Data Structures
The public functions are `hmcdrv_cache_cmd()`, `hmcdrv_cache_startup()`, and `hmcdrv_cache_shutdown()`. `struct hmcdrv_cache_entry` stores command id, filename, file size, cached offset, timeout, buffer pointer, and buffer length. `hmcdrv_cache_ftpfunc` is the backend transfer callback type from `hmcdrv_cache.h`.

Static state includes `hmcdrv_cache_file` and `hmcdrv_cache_order`, with timeout controlled by `HMCDRV_CACHE_TIMEOUT`.

## Control Flow
Startup allocates a page-order cache buffer when `cachesize` is nonzero and initializes cache state. `hmcdrv_cache_cmd()` decides whether a request can be served from cache, updates identity metadata, calls the backend transfer function on misses, and stores content when the request is cacheable and fits policy. `hmcdrv_cache_get()` validates command id, filename, EOF, offset window, and timeout before copying cached bytes into the caller buffer. Shutdown frees the allocated pages and disables caching.

## Dependencies
The file depends on page-order allocation, jiffies/time comparison, kernel string helpers, and the generic HMC FTP command structure. It is invoked under serialization by `hmcdrv_ftp.c`.

## Integration Points
`hmcdrv_ftp_do()` wraps every active backend transfer with `hmcdrv_cache_cmd()`. `hmcdrv_ftp_startup()` and the HMC drive module startup configure cache size through this file.

## Risks
The cache is global and assumes serialized callers. Stale content is bounded only by a timeout and file identity, so external media changes can be briefly hidden. Offset arithmetic must remain signed where negative `ofs` marks uncached content. Large `cachesize` values allocate higher-order pages and may fail under memory pressure.

## Test/Build Signals
Build signals include HMC drive composite object linkage. Runtime validation should cover disabled caching, cache hits for repeated reads, EOF handling, timeout expiry, filename/command mismatch misses, backend error propagation, and clean shutdown freeing the page buffer.
