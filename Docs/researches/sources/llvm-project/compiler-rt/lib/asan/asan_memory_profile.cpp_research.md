# Research: sources/llvm-project/compiler-rt/lib/asan/asan_memory_profile.cpp

## Purpose
Implements the public `__sanitizer_print_memory_profile` entry point for ASan builds that can also use LeakSanitizer. The file walks ASan heap chunks, groups live allocations by allocation stack, and prints a top-context memory profile.

## Important APIs/Data Structures
`AllocationSite` stores a StackDepot id, cumulative user size, and allocation count. `HeapProfile` accumulates live, quarantined, and other chunk counts. The exported ABI is `__sanitizer_print_memory_profile(uptr top_percent, uptr max_number_of_contexts)`.

## Control Flow
The interface calls `MemoryProfileCB` when `CAN_SANITIZE_LEAKS` is enabled. `MemoryProfileCB` locks the LSan allocator, calls `__lsan::ForEachChunk`, and passes each chunk to `ChunkCallback`. `HeapProfile::ProcessChunk` classifies each `AsanChunkView`; `HeapProfile::Print` sorts allocation sites by total size and prints stack traces until the requested percentage or context limit is reached.

## Dependencies
Depends on `asan_allocator.h` for `AsanChunkView` and heap lookup, LSan allocator iteration/locking, `sanitizer_stackdepot` for allocation stack recovery, and sanitizer printing/sorting helpers.

## Integration Points
This is an introspection API layered over the ASan allocator and LSan chunk iteration. Verbose mode also integrates with `__asan_print_accumulated_stats`.

## Risks
The grouping uses linear lookup in `HeapProfile::Insert`, so a heap with many unique allocation stacks can make profiling expensive. `HeapProfile::Print` checks that live allocated user size is nonzero; calling it when only quarantined chunks exist would hit that invariant.

## Test/Build Signals
All substantive code is guarded by `CAN_SANITIZE_LEAKS`; without it the exported function is a no-op. Useful tests need an ASan+LSan configuration and should assert output includes live allocation totals, quarantined totals, and representative StackDepot traces.
