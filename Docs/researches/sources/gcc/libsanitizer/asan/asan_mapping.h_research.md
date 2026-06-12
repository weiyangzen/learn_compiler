# Research: sources/gcc/libsanitizer/asan/asan_mapping.h

## Purpose
Defines ASan’s shadow-memory layout, address classification helpers, and memory-to-shadow translation macros for all supported architectures. This header is the canonical description of how application memory maps into ASan shadow bytes.

## Important APIs/data structures
- Constants/macros: `ASAN_SHADOW_SCALE`, `ASAN_SHADOW_OFFSET`, `ASAN_SHADOW_GRANULARITY`, `ASAN_PREMAP_SHADOW`.
- Region bounds: `kLowMemBeg/End`, `kLowShadowBeg/End`, `kHighMemBeg/End`, `kMidMemBeg/End`, `kShadowGap*`.
- Translators: `MEM_TO_SHADOW`, `SHADOW_TO_MEM`, `MemToShadowSize`, `MemToShadow`, `ShadowToMem`.
- Predicates: `AddrIsInMem`, `AddrIsInShadow`, `AddrIsInLowMem`, `AddrIsInHighMem`, `AddrIsInShadowGap`, `AddrIsAlignedByGranularity`, `AddressIsPoisoned`.
- Optional mapping profiler `AsanMappingProfile`.

## Control flow
The header first chooses a shadow offset strategy based on target OS/architecture, either a constant offset or the dynamic runtime variable `__asan_shadow_memory_dynamic_address`. For 64-bit SPARC it includes a specialized mapping header; all other targets use the generic linear mapping formulas. Callers then use the inline predicates to verify that an address belongs to a valid application region, compute its shadow byte, and inspect poison state. `AddressIsPoisoned` reads a shadow byte and compares the access offset against the stored partial-granule value.

## Dependencies
- `sanitizer_platform.h` for architecture/OS probes.
- `asan_internal.h` and runtime flags in C++ mode.
- Dynamic shadow address variable declared in `asan_interface_internal.h`.
- Optional SPARC64 specialization in `asan_mapping_sparc64.h`.

## Integration points
- Used by virtually all ASan memory checking and poisoning code.
- `asan_linux.cpp` and `asan_mac.cpp` choose the dynamic shadow start that this header then interprets.
- Interceptor, allocator, reporting, and poisoning logic all rely on `MemToShadow` and `AddressIsPoisoned`.

## Risks
- This header encodes platform ABI assumptions about virtual address space layout; errors here cause systemic false positives, false negatives, or crashes.
- Dynamic offsets and shadow-gap handling interact with runtime flags like `protect_shadow_gap`, so logic is partly compile-time and partly runtime.
- The huge matrix of target-specific comments and constants is hard to evolve safely.

## Test/build signals
- The detailed mapping comments act as an intended reference for platform tests and debugging output.
- `static const uptr kAsanMappingProfileSize = __LINE__` signals an optional profiling/debug facility for mapping helper hotness.
- Successful sanitizer operation on each target architecture is effectively a validation of this file.
