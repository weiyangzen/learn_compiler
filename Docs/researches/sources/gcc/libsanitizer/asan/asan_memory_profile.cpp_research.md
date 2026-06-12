# Research: sources/gcc/libsanitizer/asan/asan_memory_profile.cpp

## Purpose
Implements `__sanitizer_print_memory_profile`, an optional heap-profile report that summarizes live allocations by allocation stack and prints the hottest contexts. The feature is available only when leak-sanitizer support is enabled.

## Important APIs/data structures
- `struct AllocationSite { u32 id; uptr total_size; uptr count; }`
- `class HeapProfile` with `ProcessChunk`, `Print`, and private `Insert`.
- `ChunkCallback` and `MemoryProfileCB`.
- Exported interface `__sanitizer_print_memory_profile(uptr top_percent, uptr max_number_of_contexts)`.

## Control flow
When the exported function is called and `CAN_SANITIZE_LEAKS` is true, `MemoryProfileCB` constructs a `HeapProfile`, locks the LSan allocator, iterates every heap chunk through `__lsan::ForEachChunk`, unlocks, and prints a sorted summary. `ProcessChunk` categorizes each chunk as allocated, quarantined, or other; allocated chunks are grouped by allocation stack id. `Print` sorts contexts by total live bytes, emits an aggregate header, then prints stack traces until either the requested number of contexts or requested percentage of bytes has been covered.

## Dependencies
- ASan allocator views (`AsanChunkView`, `FindHeapChunkByAllocBeg`).
- LeakSanitizer chunk iteration and allocator locking.
- Sanitizer-common `InternalMmapVector`, stack depot, stack trace printing, and generic logging helpers.

## Integration points
- Read-only introspection feature layered on top of the common ASan allocator/LSan metadata.
- Can optionally print accumulated ASan allocator stats after the profile when verbosity is enabled.

## Risks
- Linear lookup in `HeapProfile::Insert` is intentionally simple and may be slow for workloads with many unique allocation sites.
- The whole feature disappears at compile time when leak sanitizer is unavailable, so callers must tolerate a no-op export.

## Test/build signals
- The `#if CAN_SANITIZE_LEAKS` split is the main build signal.
- Correct stack depot integration is visible in the printed traces for top allocation contexts.
