# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/release.h

## Purpose
`release.h` contains Scudo's generic page-release accounting logic. It converts allocator freelists into per-page free-block counters and releases contiguous page ranges that are fully covered by free blocks.

## Important APIs and Data Structures
Recorders include `RegionReleaseRecorder<MemMapT>`, `ReleaseRecorder`, `FragmentationRecorder`, and `MemoryGroupFragmentationRecorder`. `BufferPool` provides small static `uptr` buffers with a dynamic mapped fallback. `RegionPageMap` is a packed counter array with configurable counter width and static buffer reuse. `FreePagesRangeTracker` coalesces adjacent releasable pages before invoking a recorder. `PageReleaseContext` derives page/block geometry, lazily owns a `RegionPageMap`, and marks ranges or freelists. `releaseFreeMemoryToOS` is the generic algorithm that scans `PageReleaseContext` and calls the supplied recorder.

## Control Flow
Callers create a `PageReleaseContext` with block size, region count, release size, and optional page offset. They mark all-free ranges or individual free blocks into the context. `releaseFreeMemoryToOS` then iterates pages region by region, determines the expected block count per page using either the fast uniform case or a slower boundary-crossing calculation, and uses `FreePagesRangeTracker` to emit large release ranges.

## Dependencies
The file depends on common math/alignment helpers, intrusive lists, memory-map abstractions, hybrid mutexes, and thread annotations.

## Integration Points
`primary64.h` uses `PageReleaseContext`, `RegionReleaseRecorder`, `FragmentationRecorder`, and `MemoryGroupFragmentationRecorder` for primary page release and diagnostics. Other platform-level release paths can use `ReleaseRecorder` with `releasePagesToOS`.

## Risks
Block/page boundary handling is intricate, especially for blocks that straddle pages or region ends. `RegionPageMap` accessors assume valid indexes and no overflow past max counters. Static buffer pooling reduces allocation cost but introduces shared state and fallback mapping failure cases. Incorrect `ReleaseOffset` handling can shift page indexes and release the wrong range.

## Test and Build Signals
Release behavior is covered by Scudo release and primary tests. The file's static buffer definition lives in `release.cpp`, so link tests also validate that out-of-line storage is present.
