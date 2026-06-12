# Research: sources/gcc/libsanitizer/hwasan/hwasan_allocator.cpp

## Purpose
`hwasan_allocator.cpp` implements the HWASan heap allocator policy on top of sanitizer_common’s allocator framework. It applies memory tags on allocation/free, records allocation metadata and history, integrates with LeakSanitizer, and exports allocator-introspection APIs.

## Important APIs/Data Structures
Important state includes the global `allocator`, `fallback_allocator_cache`, `fallback_mutex`, `hwasan_allocator_tagging_enabled`, `tail_magic`, and `max_malloc_size`. Core data structures are `Metadata`, `HwasanChunkView`, and the LSan-facing metadata bridge. Major exported APIs are `HwasanAllocatorInit`, `hwasan_malloc`/`calloc`/`realloc`/`free` variants, `FindHeapChunkByAddress`, `__hwasan_enable_allocator_tagging`, and `__sanitizer_get_allocated_*` introspection calls.

## Control Flow
Initialization enables or disables tagging from flags, initializes the combined allocator, seeds `tail_magic`, and computes the maximum allocation size. Allocation flows through `HwasanAllocate`: validate size/RSS constraints, allocate raw memory, optionally fill memory, write tail magic, choose a tag, poison shadow via `TagMemoryAligned`, record metadata, and run malloc hooks. Free flows through `HwasanDeallocate`: validate pointer/tag correctness, verify tail magic for short granules, clear metadata, optionally fill freed memory, retag freed chunks to improve UAF detection, deallocate via thread-local or fallback cache, and push a record into the per-thread heap history ring buffer. Reallocation and alignment-specialized entry points wrap those primitives.

## Dependencies
It depends on `hwasan_allocator.h`, `hwasan_checks.h`, `hwasan_mapping.h`, `hwasan_malloc_bisect.h`, thread support, reporting, `sanitizer_common` allocator/stack depot helpers, and `lsan_common.h`.

## Integration Points
This file is consumed by the allocation wrappers, C++ new/delete wrappers, LSan chunk walking, and diagnostic/reporting code. It also depends on the platform-specific `TagMemoryAligned` implementation supplied by Linux or Fuchsia sources.

## Risks
Allocator correctness depends on tag and metadata synchronization. Short-granule handling, fallback allocation before thread initialization, and free-time retagging are the most delicate areas. Several exported statistics are placeholders (`get_free_bytes`, `get_unmapped_bytes` return `1`), so external consumers must not overinterpret them.

## Test/Build Signals
Signals include explicit error-reporting paths for oversize/OOM/alignment failures, conditional tail-magic checks, and LSan helper implementations at the bottom of the file. Interoperability with LSan and allocator hooks is a strong runtime integration signal.
