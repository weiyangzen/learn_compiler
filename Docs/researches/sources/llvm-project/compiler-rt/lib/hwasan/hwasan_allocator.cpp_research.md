# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_allocator.cpp

## Purpose
This file implements the HWASan heap allocator. It handles allocation size rounding, tag assignment, short-granule encoding, free-time poisoning, tail-overwrite checks, allocator statistics, LSan metadata access, and sanitizer allocation introspection APIs.

## Important APIs/Data Structures
Key state includes `Allocator allocator`, `fallback_allocator_cache`, `hwasan_allocator_tagging_enabled`, `tail_magic`, `max_malloc_size`, `hwasan_tag_bits`, and `fallback_alloc_tag`. Important functions are `HwasanAllocatorInit`, `HwasanAllocate`, `HwasanDeallocate`, `HwasanReallocate`, `HwasanCalloc`, public `hwasan_*` allocation wrappers, `FindHeapChunkByAddress`, and sanitizer query functions.

## Control Flow
Allocation validates size and RSS limits, rounds to the 16-byte shadow granule, allocates from the current thread cache or fallback cache, optionally fills memory, writes tail magic for short final granules, tags memory, records metadata and LSan tag state, and runs malloc hooks. Deallocation validates pointer and tag, checks tail magic, clears metadata, optionally fills freed memory, retags primary allocations for UAF detection, returns to the allocator, and records heap history.

## Dependencies
It depends on sanitizer atomics, errno, stack depot, allocator checks/reports, HWASan checks, mapping, malloc bisection, thread state, reporting, and LSan common interfaces.

## Integration Points
This file backs `hwasan_allocation_functions.cpp`, C++ new/delete wrappers, leak sanitizer chunk scanning, report-time heap lookup, and sanitizer allocator introspection APIs.

## Risks
Short-granule handling is subtle: tail magic and inline tags must match access checks and reporting. Metadata updates use atomics and are visible to LSan/reporting. Free-time poisoning skips secondary allocator chunks, so behavior differs between primary and secondary allocations.

## Test/Build Signals
Signals include allocator unit/runtime tests for malloc variants, invalid free, use-after-free, tail overwrite, leak scanning, and sanitizer allocator interface functions. Build success confirms LSan integration symbols and allocator type aliases are coherent.
