# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_poisoning.h

## Purpose
This header declares HWASan memory tagging helpers used by allocator, stack cleanup, globals, and platform support.

## Important APIs/Data Structures
It declares `TagMemory(uptr p, uptr size, tag_t tag)` for arbitrary ranges and `TagMemoryAligned(uptr p, uptr size, tag_t tag)` for already aligned ranges. `tag_t` and `uptr` come from `hwasan.h`.

## Control Flow
There is no direct control flow. The split API documents that callers can either request generic rounded tagging or provide aligned ranges for platform-efficient tagging.

## Dependencies
It includes `hwasan.h`, which brings in tag definitions, pointer helpers, flags, and mapping declarations.

## Integration Points
`hwasan_poisoning.cpp` implements `TagMemory`, while platform files implement `TagMemoryAligned`. Core runtime, allocator, exception unwinding, and module unload paths depend on these declarations.

## Risks
`TagMemoryAligned` is platform-implemented, so behavior differs between Linux and Fuchsia. Callers must respect alignment requirements when using the aligned API directly.

## Test/Build Signals
Build success confirms platform implementations are linked. Runtime memory-tagging tests validate both rounded and aligned paths.
