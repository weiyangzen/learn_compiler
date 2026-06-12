# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_haiku.cpp

## Purpose
Provides Haiku process-area enumeration for sanitizer memory maps and module dumping.

## Important APIs/Data Structures
- `MemoryMappingLayout::Reset` resets the Haiku area cookie.
- `MemoryMappingLayout::Next` converts `area_info` from `get_next_area_info` into `MemoryMappedSegment`.
- `GetMemoryProfile` is present as an empty stub.

## Control Flow
Iteration calls `get_next_area_info(B_CURRENT_TEAM, &cookie, &info)` until it fails. Each returned area becomes a segment with address, size, zero offset, translated read/write/execute flags, and a copied area name. `DumpListOfModules` mirrors the common module-dumping loop.

## Dependencies
Depends on Haiku `<kernel/OS.h>` area APIs, `B_CURRENT_TEAM`, area protection flags, and sanitizer common module structures.

## Integration Points
Supports Haiku builds of sanitizer module listing and symbolization. It bypasses the common Unix map buffer/cache path.

## Risks
Offset is always zero, so module base computations may be less precise than ELF `/proc` platforms. `GetMemoryProfile` is a no-op. Area names may not correspond to filesystem module paths.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Haiku builds should confirm area enumeration, permission conversion, and module-list output with loaded shared libraries.
