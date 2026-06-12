# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_quarantine.h

## Purpose
Defines the generic sanitizer quarantine used to delay recycling of freed allocator chunks, improving use-after-free detection while bounding memory overhead.

## Important APIs/Data Structures
- `QuarantineBatch` stores up to 1021 chunk pointers plus accounting size.
- `Quarantine<Callback, Node>` owns global cache state, size limits, and recycle logic.
- `QuarantineCache<Callback>` is the per-thread or temporary batch list with atomic size accounting.
- The callback contract supplies `PreQuarantine`, `RecyclePassThrough`, `Allocate`, `Recycle`, and `Deallocate` behavior.

## Control Flow
`Put` either pre-quarantines and enqueues a chunk into the thread cache or immediately recycles it when limits disallow quarantine. Oversized thread caches drain into the global cache. If the global cache exceeds the max size, `Recycle` merges sparse batches when overhead is high, dequeues enough oldest batches to fall below the low watermark, unlocks, and calls callback recycling on each chunk.

## Dependencies
Depends on sanitizer atomics, spin mutexes, intrusive lists, prefetch/check macros, and allocator-specific callback implementations supplied by sanitizers.

## Integration Points
ASan-style allocators instantiate this template to manage freed chunks. `PrintStats` integrates with allocator stats when the world is stopped.

## Risks
Correctness depends on accurate chunk sizes and callback behavior. Size accounting is relaxed-atomic and assumes cache ownership discipline. Batch overhead can dominate if merging is ineffective. `DrainAndRecycle` and `Recycle` lock ordering must avoid allocator deadlocks.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Allocator tests should cover zero quarantine, dynamic cache-size changes, oversized chunks, batch merging, FIFO recycling, and stats output.
