# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_procmaps_mac_test.cpp

## Purpose
This Apple-only test verifies that Mach-O memory mapping iteration respects the declared load-command bounds for instrumented and uninstrumented images.

## Important APIs/Data Structures
It defines `MemoryMappingLayoutMock`, derived from `MemoryMappingLayout`, and constructs mock Mach-O load commands including `uuid_command`, `dylib_command`, and a trap command with huge size. It uses `MemoryMappedSegment` and overrides `CurrentImageHeader`.

## Control Flow
The mock copies a real image header, appends commands that should or should not be processed, and forces one-image iteration. Tests call `Next` until exhaustion and assert the current load-command offset never exceeds `sizeofcmds`, ending exactly at the declared size.

## Dependencies
The file is guarded by `SANITIZER_APPLE` and depends on Mach-O loader/dyld headers, sanitizer procmaps, STL vector, and GoogleTest.

## Integration Points
Darwin procmaps code feeds loaded module discovery and symbolization. This test protects against over-reading Mach-O load commands while scanning modules.

## Risks
The mock relies on current Mach-O layout and the process's own image header. C++ designated initializers and Apple SDK details can affect compilation.

## Test/Build Signals
Passing on Apple targets indicates `MemoryMappingLayout::Next` honors load-command boundaries for both sanitizer-instrumented and uninstrumented dylib names.
