# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/map_test.cpp

## Purpose
This test file validates Scudo memory mapping abstractions, including page-size caching, resident-page accounting, releasing pages to the OS, zeroing, reserved no-access memory, remapping with guard pages, growth, and unmap death behavior.

## Important APIs/Data Structures
The tests use `scudo::MemMapT`, `scudo::ReservedMemoryT`, `getPageSizeCached`, `getResidentPages`, `releasePagesToOS`, `releaseAndZeroPagesToOS`, `map`, `remap`, `unmap`, `dispatch`, `create`, `release`, `isAllocated`, and `isCreated`. `MappingName` supplies a consistent mapping label.

## Control Flow
Tests allocate page-sized ranges, touch memory, measure resident pages, release and retouch mappings, and assert zero-filled behavior. Death tests verify writing to reserved no-access memory, writing after unmap, and crossing guard-page boundaries. `MapGrowUnmap` dispatches reserved memory and remaps adjacent pages incrementally. `Zeroing` also exercises fallback zeroing after `mlock` can cause `madvise` failure on Linux.

## Dependencies
The file includes `common.h`, `mem_map.h`, the unit test shim, `<algorithm>`, `<string.h>`, `<unistd.h>`, and Linux `<sys/mman.h>` when applicable. Several assertions are gated or skipped based on `SCUDO_LINUX` and `SCUDO_ANDROID`.

## Integration Points
The mapping layer backs both primary and secondary allocators, guard pages, cache release, MTE mappings, and allocator stats. These tests validate the OS-facing behavior that allocator tests rely on for resident-memory and guard-page semantics.

## Risks
Resident-page behavior is OS-dependent; Android gets more granular mincore expectations while other Linux builds mainly validate fully resident ranges. Death tests may be sensitive to unrelated remapping after unmap, so some loops repeat writes to reduce false negatives.

## Test/Build Signals
Passing tests show map/remap/unmap, release, zeroing, and guard-page behavior works on the target platform. Skips are expected for Linux-only resident-page tests on non-Linux systems.
