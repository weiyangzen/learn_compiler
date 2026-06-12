# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_linux.cpp

## Purpose
Implements Linux `/proc/self/maps` reading and line-by-line parsing into sanitizer memory-mapping segments.

## Important APIs/Data Structures
- `ReadProcMaps` fills `ProcSelfMapsBuff` by reading `/proc/self/maps`.
- `MemoryMappingLayout::Next` parses one map line into `MemoryMappedSegment`.
- `IsOneOf` validates permission characters while parsing.

## Control Flow
`ReadProcMaps` returns a null/zero buffer on read failure. `Next` checks for an error or end of buffer, locates the next newline, parses hex start/end/offset, permission bits, device and inode fields, skips spaces, copies the optional filename, then advances to the following line.

## Dependencies
Depends on Linux `/proc`, shared numeric parsers from `sanitizer_procmaps_common.cpp`, sanitizer file-buffer helpers, and protection constants from `sanitizer_procmaps.h`.

## Integration Points
This is the concrete Linux backend used by `MemoryMappingLayout`, module enumeration, symbolization, leak checking, and memory profile support from the common file.

## Risks
The parser uses `CHECK` for expected field separators and can terminate on malformed map lines. Filename copying truncates to caller buffer. It intentionally tolerates QEMU missing a trailing space before the pathname.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Linux tests should include anonymous mappings, named files, shared/private protection bits, and environments where `/proc/self/maps` is unavailable or restricted.
