# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/size_class_allocator.h

## Purpose
`size_class_allocator.h` provides the local-cache and no-cache frontends used by size-class primary allocators. These adapters translate single allocation/free calls into batched `popBlocks` and `pushBlocks` operations on the primary.

## Important APIs and Data Structures
`SizeClassAllocatorLocalCache<SizeClassAllocator>` keeps a `PerClass` cache with `Count`, `MaxCount`, class size, and compact pointers. It exposes `init`, `destroy`, `allocate`, `deallocate`, `drain`, `getBatchClassBlock`, stats, and `getMaxCached`. `SizeClassAllocatorNoCache<SizeClassAllocator>` has the same outer API but forwards normal classes directly to the primary and keeps only a small batch-class storage array because primary batch-class popping must take whole batches.

## Control Flow
The local-cache `allocate` refills half the max cached count when empty, pops one compact pointer from the per-class array, updates stats, and decompacts it. `deallocate` drains half the cache if full, appends the compact pointer, updates stats, and returns whether the drain happened. `drain` drains normal classes first and batch class last. The no-cache variant pops or pushes one normal block per call and uses a counter heuristic to signal when page release may be useful.

## Dependencies
The file depends on internal definitions, intrusive list declarations, platform macros, fatal reporting, stats, and string formatting.

## Integration Points
`primary64.h` chooses either local-cache or no-cache mode through `Config::getEnableBlockCache`. The adapters call primary APIs including `popBlocks`, `pushBlocks`, `compactPtr`, `decompactPtr`, and `getSizeByClassId`. They link `LocalStats` into `GlobalStats` for allocator-wide accounting.

## Risks
Batch-class handling is constrained by primary allocator invariants. Local cache stats intentionally exclude batch-class metadata movements by setting batch-class `ClassSize` to zero. Draining order is important because normal-class drains may need batch-class blocks for freelist metadata.

## Test and Build Signals
Primary allocator, stats, and size-class-map tests instantiate these adapters. Thread-safety warnings are enabled in Scudo unit-test builds when the compiler supports them.
