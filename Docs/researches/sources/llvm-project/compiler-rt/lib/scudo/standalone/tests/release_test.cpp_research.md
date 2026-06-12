# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/release_test.cpp

## Purpose
This file tests Scudo's page-release algorithms: packed page maps, free-page range tracking, marking free blocks or ranges as releasable, partial-region release behavior, single-block edge cases, and reusable release-buffer pooling.

## Important APIs/Data Structures
The core Scudo types are `RegionPageMap`, `FreePagesRangeTracker`, `PageReleaseContext`, `releaseFreeMemoryToOS`, and `BufferPool`. Local helpers include `StringRangeRecorder`, `ReleasedPagesRecorder`, and template `FreeBatch<SizeClassMap>`, a simplified transfer batch compatible with `SinglyLinkedList`.

## Control Flow
`RegionPageMap` tests validate counter packing, `inc`, `incN`, `incRange`, and `get` across counter widths. `FreePagesRangeTracker` converts boolean page streams into release ranges and compares compact string reports. Template tests generate free block lists across size-class maps, mark pages through `markFreeBlocksInRegion` or `markRangeAsAllCounted`, call `releaseFreeMemoryToOS`, and verify no page touched by a live block is released. Partial-region and single-block tests target boundary cases around release base, last block, and page alignment. `BufferPool` exhausts static buffers and checks fallback allocation.

## Dependencies
The file includes `list.h`, `release.h`, `size_class_map.h`, the unit test shim, and standard containers/random utilities. It instantiates tests for `DefaultSizeClassMap`, `AndroidSizeClassMap`, and `FuchsiaSizeClassMap`.

## Integration Points
Release logic is used by the primary allocator to return fully free pages to the OS. The tests isolate the algorithm from OS mapping calls by using recorder objects, giving deterministic validation of which pages would be released.

## Risks
The random free-list generation is deterministic through fixed state but still complex; failures may be hard to minimize. The simplified `FreeBatch` must keep enough shape compatibility with production transfer batches. Tests validate page selection, not actual kernel resident-memory reduction.

## Test/Build Signals
Passing tests confirm release-page counter packing, free-range coalescing, full and partial region marking, size-class-map coverage, and buffer-pool fallback behavior. Assertion failures identify exact page accounting mismatches.
