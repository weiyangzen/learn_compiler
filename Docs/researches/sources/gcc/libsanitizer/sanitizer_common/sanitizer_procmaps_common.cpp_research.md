# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_common.cpp

## Purpose
This file contains the shared logic for text- or buffer-backed process-map iteration on Linux, FreeBSD, NetBSD, and Solaris. It centralizes map caching, numeric parsing helpers, module-list extraction, and `/proc/self/smaps` RSS parsing.

## Important APIs/Data Structures
The key state is `cached_proc_self_maps` protected by `cache_lock`. Important entry points are `MemoryMappingLayout` construction/destruction, `CacheMemoryMappings`, `LoadFromCache`, `DumpListOfModules`, `ParseDecimal`, `ParseHex`, and `ParseUnixMemoryProfile`.

## Control Flow
The constructor optionally refreshes the cache, reads current mappings, and falls back to cached data if the live read failed. `DumpListOfModules` resets iteration, walks all segments, derives a base address from mapping start and file offset, and builds `LoadedModule` records; `ParseUnixMemoryProfile` scans `smaps` text line-by-line and calls back when it reaches `Rss:` lines.

## Dependencies
It depends on platform-specific `ReadProcMaps`, `LoadedModule`, mmap utilities, `InternalMmapVector`, and `StaticSpinMutex`. The RSS parser also depends on file I/O helpers like `ReadFileToBuffer`.

## Integration Points
Every Unix-like procmaps backend other than Apple/Fuchsia uses this file's cache and module-dumping path. The parsed module list is later consumed by symbolizer code, and the RSS profile path feeds memory-usage reporting.

## Risks
`ParseUnixMemoryProfile` explicitly assumes well-formed `smaps` input and patches the tail of the buffer instead of doing full bounds-safe parsing, so truncated content can still be dangerous if assumptions change. Cached map buffers are shared by pointer, so lifetime and refresh ordering must stay aligned with the destructor's special-case unmap logic.

## Test/Build Signals
The file builds only for the supported Unix targets listed in the preprocessor guard. Runtime signals are the ability to symbolize modules when `/proc/self/maps` is blocked and the absence of `CHECK` failures while scanning `smaps`.
