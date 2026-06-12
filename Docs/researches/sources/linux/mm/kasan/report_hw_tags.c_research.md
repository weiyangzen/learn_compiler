# Research: sources/linux/mm/kasan/report_hw_tags.c

## Purpose
`report_hw_tags.c` provides hardware tag-based KASAN report helpers. Unlike shadow-byte modes, it reads architectural memory tags, treats the faulting address as the first bad address, computes allocation size by scanning memory tags, and prints pointer versus memory tag details.

## Important APIs and Data Structures
- `kasan_find_first_bad_addr()` returns the untagged fault address because hardware faults identify the invalid tagged access granule.
- `kasan_get_alloc_size()` scans object granules with `hw_get_mem_tag()` until `KASAN_TAG_INVALID`.
- `kasan_metadata_fetch_row()` fills diagnostic rows with hardware memory tags.
- `kasan_print_tags()` prints pointer tag and memory tag for the bad address.
- The main data values are architectural memory tags, `KASAN_GRANULE_SIZE`, `META_BYTES_PER_ROW`, and `KASAN_TAG_INVALID`.

## Control Flow
Common report code calls these helpers after detecting a hardware-tag KASAN fault. The first bad address is simply `kasan_reset_tag(addr)`. Allocation-size detection iterates granule-by-granule over the slab object; every valid memory tag extends the allocation, and the first invalid tag terminates the calculated size.

Metadata row generation converts each displayed memory granule into its hardware tag so the common printer can reuse the same "memory state around address" layout used by other KASAN modes.

## Dependencies
The file depends on hardware tag primitives from `kasan.h`, including `hw_get_mem_tag()`, generic tag helpers such as `kasan_reset_tag()`, KASAN granule constants, and common report code that supplies the report scaffolding.

## Integration Points
- Used only in `CONFIG_KASAN_HW_TAGS` builds.
- Common `report.c` calls these functions when it prints object context and memory metadata.
- Hardware tag suppression and asynchronous reporting are handled in common reporting, while this file is responsible for tag data extraction.

## Risks
- Allocation-size inference is best-effort; freed objects with invalid tags return 0 and common code falls back to cache object size.
- The implementation assumes hardware tag KASAN calls `kasan_find_first_bad_addr()` only for normal memory accesses where the address already points at the bad granule.
- Hardware tag values are sampled during reporting and can race with concurrent allocator activity.

## Test/Build Signals
- Build with `CONFIG_KASAN_HW_TAGS` and architecture support for `hw_get_mem_tag()`.
- Reports should include "Pointer tag" and "memory tag" lines and meaningful memory-tag rows.
- Tests should cover valid/invalid tag boundaries, freed object size fallback, and asynchronous fault reporting from common `kasan_report_async()`.
