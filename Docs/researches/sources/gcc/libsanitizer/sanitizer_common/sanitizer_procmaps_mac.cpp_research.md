# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_mac.cpp

## Purpose
This file implements Mach-O image and segment enumeration for Apple platforms. It replaces procfs parsing with dyld image walking, section-aware range extraction, UUID capture, and module-map validation.

## Important APIs/Data Structures
`MemoryMappedSegmentData` tracks segment name, section count, current load-command cursor, and slide-adjusted base address. The main APIs are `MemoryMappingLayout::Reset`, `Next`, `CurrentImageHeader`, `DumpListOfModules`, `MemoryMappedSegment::AddAddressRanges`, `ModuleArchFromCpuType`, and the dyld-header helpers.

## Control Flow
`Reset` initializes iteration over dyld images and load commands. `Next` lazily sets up each Mach-O header, records arch/UUID/instrumentation state, scans `LC_SEGMENT` or `LC_SEGMENT_64` commands, skips `__LINKEDIT`, computes slid virtual ranges, and returns one segment at a time; `DumpListOfModules` then coalesces segments by filename and optionally refines non-executable ranges to section granularity.

## Dependencies
It depends on Mach and dyld APIs, Mach-O load-command structs, `LoadedModule`, common allocator/vector helpers, and Apple platform support from the sanitizer runtime. The file also carries a fallback implementation of Blocks ABI scaffolding for shared-cache iteration when compiler blocks support is unavailable.

## Integration Points
The generated module list feeds symbolization and backtrace reporting on macOS/iOS. `VerifyMemoryMapping` uses the same module dump path to detect overlapping ranges and emits warnings that directly affect trust in sanitizer backtraces.

## Risks
`_dyld_image_count` iteration is noted as thread-unsafe, and dyld itself requires special handling because it is omitted from normal image APIs. The macOS 13+ shared-cache path is complex, platform-version-sensitive, and falls back to VM-region probing if cache lookup fails.

## Test/Build Signals
The file builds only on `SANITIZER_APPLE`. Runtime signals include overlap warnings from `VerifyMemoryMapping`, correct UUID/arch propagation into modules, and successful backtrace symbolization on both old and shared-cache-heavy macOS versions.
