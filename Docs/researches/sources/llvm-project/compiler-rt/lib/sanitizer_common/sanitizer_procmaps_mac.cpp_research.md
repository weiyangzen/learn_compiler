# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_mac.cpp

## Purpose
Implements Apple process module and segment iteration using Mach-O dyld image metadata, with special handling for dyld itself and Mach-O sections.

## Important APIs/Data Structures
- `MemoryMappedSegmentData` tracks segment name, section count, load-command cursor, load-command type, and slide.
- `MemoryMappedSegment::AddAddressRanges` can add whole segments or individual non-executable sections.
- `MemoryMappingLayout::Next` walks dyld images and Mach-O load commands.
- Helpers include `VerifyMemoryMapping`, `get_dyld_hdr`, `NextSegmentLoad`, `ModuleArchFromCpuType`, `FindUUID`, and `IsModuleInstrumented`.

## Control Flow
Construction resets the dyld iterator and verifies non-overlapping module ranges. `Reset` starts from `_dyld_image_count()` and counts down through images plus synthetic dyld. For each image, `Next` reads the Mach header, initializes load-command cursor, records architecture/UUID/instrumentation, and returns each non-`__LINKEDIT` segment via `NextSegmentLoad`. `DumpListOfModules` groups adjacent segments with the same filename and adds section ranges when available.

## Dependencies
Depends on Mach-O loader definitions, dyld APIs, Mach VM APIs, sanitizer module structures, and macOS version helpers. macOS 13+ dyld lookup may use shared-cache APIs and weak `_dyld_get_dyld_header`.

## Integration Points
Used by Apple sanitizer symbolization, module listing, libignore, and backtrace reporting. UUID and architecture fields feed formatted module locations and external symbolizer commands.

## Risks
Dyld image iteration is noted as thread-unsafe. Dyld header discovery is complex and version-dependent, especially macOS 13+ shared-cache behavior. `CHECK` guards invalid CPU subtypes and load-command bounds. Overlapping mappings only warn but can make backtraces unreliable.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Apple tests should cover x86_64, arm64, arm64e, shared-cache dyld, section-level ranges, and dynamically loaded/unloaded images.
