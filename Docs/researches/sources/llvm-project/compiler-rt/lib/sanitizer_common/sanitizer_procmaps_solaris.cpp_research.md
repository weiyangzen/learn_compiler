# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_solaris.cpp

## Purpose
Implements Solaris process-map reading from `/proc/self/xmap` and conversion of `prxmap_t` entries into sanitizer mappings.

## Important APIs/Data Structures
- `ReadProcMaps` opens, sizes, reads, and stores `/proc/self/xmap`.
- `MemoryMappingLayout::Next` translates `prxmap_t` address, size, offset, flags, and map name.

## Control Flow
The reader opens `xmap`, gets file size, allocates an oversized buffer, reads entries, and records the result in `ProcSelfMapsBuff`. Iteration casts the current pointer to `prxmap_t`, maps `MA_READ`, `MA_WRITE`, `MA_EXEC`, and `MA_SHARED` into sanitizer protection bits, resolves `/proc/self/path/<mapname>` with `readlink`, and advances by one `prxmap_t`.

## Dependencies
Depends on Solaris procfs, `fcntl`, `limits.h`, sanitizer file wrappers, and the common Unix `MemoryMappingLayout` ownership/caching code.

## Integration Points
Supplies Solaris module-list data to sanitizer symbolization and reporting. Solaris memory-profile parsing is inherited from the common `/proc/self/smaps` path when available by macro.

## Risks
`ReadProcMaps` uses `CHECK` on open, size, and read. Map-name resolution can fail and turns the mapping anonymous. The code assumes `xmap` consists of fixed-size `prxmap_t` records.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Solaris builds should verify named and anonymous mappings, shared mappings, and `/proc/self/path` resolution.
