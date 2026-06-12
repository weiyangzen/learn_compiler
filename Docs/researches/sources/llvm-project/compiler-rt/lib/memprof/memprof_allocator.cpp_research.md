# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_allocator.cpp

## Purpose
Implements MemProf's allocator, allocation metadata, shadow-counter clearing, deallocation aggregation into MemInfoBlocks, profile dumping, sanitizer allocator interface, and public profile dump/reset entry points.

## Important APIs/Data Structures
Important structures and APIs include `ChunkHeader`, `MemprofChunk`, `LargeChunkHeader`, `Allocator`, `GetShadowCount`, `GetShadowCountHistogram`, `ClearShadow`, `Allocator::Allocate`, `Deallocate`, `Reallocate`, `Calloc`, `InsertLiveBlocks`, `FinishAndWrite`, `memprof_malloc` family wrappers, `__sanitizer_get_allocated_size`, `__memprof_profile_dump`, and `__memprof_profile_reset`.

## Control Flow
Allocation ensures initialization, checks RSS and size limits, rounds alignment, allocates extra header space, records CPU/timestamp/stack id, clears shadow counters for the allocation, updates stats, and returns user memory. Deallocation exchanges requested size to zero, creates a MIB from shadow counts and lifetime data, merges it into `MIBMap`, updates stats, clears large-chunk magic, and returns memory to the allocator. Dumping locks the allocator, inserts live blocks, and writes text or raw profile output.

## Dependencies
Depends on MemProf mapping, MIB map, raw-profile serialization, stack capture, thread state, `profile/MemProfData.inc`, sanitizer allocator checks, reports, flags, file IO, StackDepot, and common malloc hooks.

## Integration Points
Integrates with malloc/C++ interceptors, instrumentation access callbacks through shadow counters, thread-local malloc storage, report file output, sanitizer allocator interface functions, and raw profile consumers. `FinishAndWrite` is called at exit, on deadly signals, or through `__memprof_profile_dump`.

## Risks
Risks include metadata corruption around aligned allocations, shadow range off-by-one errors, races with deallocation and dumping, histogram allocation ownership, stack-id aggregation errors, and initialization-time calls before CPU/timestamp facilities are safe. The `user_requested_size` atomic is the allocation liveness marker.

## Test/Build Signals
Build signals include x86_64 allocator support from the header and successful linkage with `profile/MemProfData.inc`. Tests should cover every allocation API, aligned/large allocations, realloc zero policy, profile dump/reset, live-block insertion, histogram and non-histogram modes, and sanitizer allocator interface queries.

