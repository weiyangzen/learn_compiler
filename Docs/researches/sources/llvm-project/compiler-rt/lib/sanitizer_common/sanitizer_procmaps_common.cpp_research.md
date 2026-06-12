# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_common.cpp

## Purpose
Implements shared process-map parsing and module dumping for Linux, FreeBSD, NetBSD, and Solaris. It also supplies Unix `/proc/self/smaps` memory-profile parsing for platforms that expose RSS details there.

## Important APIs/Data Structures
- Static `cached_proc_self_maps` and `cache_lock` hold a fallback copy of map data.
- `ParseDecimal`, `ParseHex`, `IsDecimal`, and `IsHex` wrap a base-generic numeric parser.
- `MemoryMappedSegment::AddAddressRanges` maps a segment into `LoadedModule` ranges.
- `MemoryMappingLayout` constructor/destructor/cache methods manage `ProcSelfMapsBuff` ownership.
- `ParseUnixMemoryProfile` calls a `fill_profile_f` callback for parsed RSS records.

## Control Flow
Construction can refresh the global cache, then reads current maps through platform `ReadProcMaps`; if the read fails and caching is enabled, it loads the cached buffer. `Reset` rewinds the current pointer. `DumpListOfModules` iterates segments, skips anonymous mappings, computes a base address, and pushes `LoadedModule` objects. Memory profiling reads `smaps`, patches the final bytes to simplify parsing, scans mapping headers and `Rss:` lines, and invokes the callback.

## Dependencies
Depends on platform `ReadProcMaps`, `UnmapOrDie`, `ReadFileToBuffer`, `InternalMmapVector`, `LoadedModule`, and sanitizer mutex/placement-new support. The file is compiled only for BSD/Linux/NetBSD/Solaris macro combinations.

## Integration Points
Platform procmaps files provide the raw map buffer and parsing of individual entries. The symbolizer and module-list code use `DumpListOfModules`; memory statistics consumers use `GetMemoryProfile`.

## Risks
`ParseUnixMemoryProfile` assumes mostly well-formed input and explicitly notes malformed/truncated input can crash without the end-buffer patch. Cache ownership is subtle: cached buffers are shared and must not be unmapped by ordinary layout destruction. Base-address calculation has PIE/non-PIE assumptions.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Also exercise `GetMemoryProfile` with representative `smaps` input and sandboxed `/proc/self/maps` failure paths.
