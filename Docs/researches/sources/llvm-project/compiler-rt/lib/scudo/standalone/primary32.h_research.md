# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/primary32.h

## Purpose
`primary32.h` implements Scudo’s 32-bit-style size-class primary allocator, usable in constrained address-space layouts. It maps aligned regions, splits them into size-class blocks, shuffles block order, caches free blocks through batches, and can release unused physical pages back to the OS.

## Important APIs/data structures
`SizeClassAllocator32<Config>` exposes initialization, test unmap/verification, pointer compaction, `popBlocks`, `pushBlocks`, disable/enable, block iteration, stats, fragmentation info, option setting, and release-to-OS. Key internal structures are `SizeClassInfo`, `BlocksInfo`, `ReleaseToOsInfo`, `ByteMap PossibleRegions`, batch and batch-group lists, region stash, and `AtomicOptions`.

## Control flow
`init` seeds per-class random state and release intervals. `popBlocks` removes blocks from class free lists, populating from a newly mapped or current region if empty. `populateFreeList` carves blocks from a region, shuffles them by memory group, and pushes them into batch groups. `pushBlocks` sorts blocks by group and returns them to free lists. Release-to-OS checks thresholds/timing, marks free blocks in page-release context, and calls `releaseFreeMemoryToOS`.

## Dependencies
It depends on allocator common structures, bytemap, `common.h`, intrusive lists, options, release logic, reports, size-class helpers, stats, strings, thread annotations, and tracing.

## Integration points
`combined.h` uses this allocator through `PrimaryT` for small allocations and TSD local caches. The bytemap supports chunk iteration. Release-to-OS integrates with platform memory-map/page-release functions.

## Risks
BatchClass blocks are self-contained and have subtle invariants. Lock order in disable/enable matters. Fragmentation and page-release heuristics trade CPU time against RSS. Fuchsia and Trusty are explicitly unsupported.

## Test/build signals
Primary allocator unit tests, cache tests, release-to-OS tests, fragmentation stats, fuzzing, and 32-bit or primary32-config builds validate this file.
