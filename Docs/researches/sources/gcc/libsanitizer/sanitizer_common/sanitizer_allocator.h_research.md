# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator.h

## Purpose
This is the umbrella header for sanitizer allocator infrastructure. It collects shared allocator declarations, small helper routines, and the template components that implement primary, secondary, local-cache, and combined allocator behavior.

## Important APIs/data structures
- Global allocator-naming and behavior APIs: `PrimaryAllocatorName`, `SecondaryAllocatorName`, `AllocatorMayReturnNull`, `SetAllocatorMayReturnNull`, `IsAllocatorOutOfMemory`, `SetAllocatorOutOfMemory`, `IsRssLimitExceeded`, `SetRssLimitExceeded`.
- Helper types/functions: `ForEachChunkCallback`, `Rand`, `RandN`, `RandomShuffle`, `NoOpMapUnmapCallback`.
- Included allocator building blocks: size-class maps, stats, `sanitizer_allocator_primary64.h`, `sanitizer_allocator_primary32.h`, `sanitizer_allocator_local_cache.h`, `sanitizer_allocator_secondary.h`, and `sanitizer_allocator_combined.h`.

## Control flow
The header contains only lightweight inline control flow, mainly the PRNG and shuffle helpers. The real allocator algorithms live in the included template headers.

## Dependencies
It includes a broad base of sanitizer-common facilities: maps, stacks, lists, libc helpers, local address-space views, mutexes, procmaps, and type traits.

## Integration points
This header is the primary include used by sanitizer runtimes that need allocator internals, including LSan. It is also the required enclosing header for several allocator template fragments in this work item.

## Risks
Because it is an umbrella header, include-order mistakes or transitive dependency changes can have wide compile-time fallout. The large surface area also makes it easy to accidentally depend on internal allocator details that should stay encapsulated.

## Test/build signals
Build-wise, this file is the aggregator that must successfully include every allocator subcomponent. Runtime-wise, the inline helpers and exposed global state toggles indicate that allocator tests should cover both algorithmic behavior and behavior-switching flags such as `allocator_may_return_null`.
