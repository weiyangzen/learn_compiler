# Research: sources/linux/mm/kmsan/shadow.c

## Purpose

`shadow.c` implements KMSAN metadata address translation and page metadata setup. It maps real kernel addresses to shadow/origin storage, provides dummy metadata for untracked accesses, copies page metadata, handles page allocation/free metadata state, creates vmalloc metadata mappings, and attaches boot-time metadata pages.

## Important APIs/Data Structures

- `shadow_page_for(page)` and `origin_page_for(page)` use `struct page` KMSAN metadata links.
- `dummy_load_page` and `dummy_store_page` safely absorb metadata accesses when real metadata is unavailable.
- `vmalloc_meta()` translates vmalloc and module addresses into KMSAN shadow/origin virtual ranges.
- `kmsan_get_shadow_origin_ptr()` returns metadata pointers to compiler instrumentation.
- `kmsan_get_metadata()` is the central address-to-shadow/origin lookup for direct, arch-specific, vmalloc, and module memory.
- `kmsan_copy_page_meta()`, `kmsan_alloc_page()`, and `kmsan_free_page()` maintain metadata across page copy/allocation/free.
- `kmsan_vmap_pages_range_noflush()` maps shadow/origin pages for vmapped ranges.
- `kmsan_init_alloc_meta_for_range()` and `kmsan_setup_meta()` attach metadata pages during early boot and memblock release.

## Control Flow

Metadata lookup aligns origin accesses to `KMSAN_ORIGIN_SIZE`, handles vmalloc/module ranges through fixed shadow/origin address windows, asks the architecture for special metadata mappings, then falls back to `virt_to_page()` and per-page metadata pointers. If metadata is unavailable to compiler instrumentation, loads read from a zeroed dummy page and stores write to a throwaway dummy page.

Page allocation either clears metadata for zeroed or pre-runtime allocations, or fills shadow with poison and origins with a fresh allocation stack handle. Page free poisons memory with a use-after-free origin. Vmap metadata setup builds arrays of the underlying pages' shadow and origin pages, maps them into the vmalloc metadata ranges, and flushes TLB/cache state.

Boot metadata setup allocates parallel shadow/origin memory with memblock and links each real page to its metadata pages. `kmsan_setup_meta()` performs the same linkage for page blocks obtained from the memblock handoff scheme.

## Dependencies

This file depends on architecture KMSAN helpers (`arch_kmsan_get_meta_or_null`, `kmsan_virt_addr_valid`, KMSAN virtual range constants), TLB/cache flush APIs, vmalloc mapping internals, memblock, page allocator data structures, slab allocation for temporary page arrays, and core KMSAN poison/origin helpers.

## Integration Points

Compiler hooks call `kmsan_get_shadow_origin_ptr()` through `instrumentation.c`. Core and hooks call `kmsan_get_metadata()` when checking, poisoning, copying, and mapping metadata. Page allocator hooks call `kmsan_alloc_page()` and `kmsan_free_page()`. Boot initialization in `init.c` relies on `kmsan_init_alloc_meta_for_range()` and `kmsan_setup_meta()`.

## Risks

Returning dummy metadata hides bugs for untracked memory by design, so incorrect metadata setup causes false negatives. Vmalloc/module shadow calculations are architecture-range sensitive. Origin addresses must be aligned or origin slots can be corrupted. Page allocation assumes metadata pages exist for the real page; missing `kmsan_setup_meta()` linkage can crash when dereferencing `page_address(shadow)`. Vmap error handling must release temporary arrays and avoid half-valid mappings.

## Test/Build Signals

KUnit signals include initialized/uninitialized page tests, high-order UAF tests, vmap/vmalloc initialization tests, guarded vmalloc memset, memcpy propagation, and explicit metadata checks. Build signals include architecture KMSAN constants resolving and `shadow.o` compiling as a non-instrumented runtime object.
