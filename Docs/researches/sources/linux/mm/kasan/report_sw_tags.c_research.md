# Research: sources/linux/mm/kasan/report_sw_tags.c

## Purpose
`report_sw_tags.c` implements software tag-based KASAN report helpers. It compares pointer tags against shadow-stored memory tags, computes tagged allocation sizes, fetches shadow tag rows, prints tag mismatches, and provides a reduced stack address description for software-tag stack reports.

## Important APIs and Data Structures
- `kasan_find_first_bad_addr()` walks granules until the shadow tag differs from the pointer tag.
- `kasan_get_alloc_size()` scans object shadow tags until `KASAN_TAG_INVALID`.
- `kasan_metadata_fetch_row()` copies shadow tag bytes into the common metadata display buffer.
- `kasan_print_tags()` reports the pointer tag and shadow memory tag.
- `kasan_print_address_stack_frame()` identifies that the address belongs to the current task stack when `CONFIG_KASAN_STACK` is enabled.

## Control Flow
Common reporting passes a tagged access address and size. The helper extracts the pointer tag with `get_tag()`, resets the address for metadata lookup, and advances through shadow granules while the shadow tag matches. The first mismatched shadow byte becomes the first bad address.

Allocation size is derived by walking the object's shadow bytes. Any value other than `KASAN_TAG_INVALID` is treated as accessible tagged allocation space; the first invalid byte stops the scan. Metadata and tag printing are then consumed by the common report layout.

## Dependencies
The file depends on software tag shadow storage, `get_tag()`, `kasan_reset_tag()`, `kasan_mem_to_shadow()`, `addr_has_metadata()`, slab cache sizing, and common reporting hooks declared in `kasan.h`.

## Integration Points
- Used by common `report.c` for `CONFIG_KASAN_SW_TAGS` mode-specific report completion and display.
- The runtime checker in `sw_tags.c` detects tag mismatches and calls `kasan_report()`, which reaches these helpers.
- Stack descriptions integrate with the common address description printer but do not decode compiler stack-frame object metadata like generic KASAN.

## Risks
- Shadow tag reads are best-effort diagnostic reads and can race with allocator retagging.
- Pointer tag `KASAN_TAG_KERNEL` is treated specially in the checker, so reports here generally reflect non-kernel-tag mismatches.
- Allocation-size inference cannot distinguish all freed-object cases beyond `KASAN_TAG_INVALID`.

## Test/Build Signals
- Build with `CONFIG_KASAN_SW_TAGS` and, separately, `CONFIG_KASAN_STACK`.
- Tests should validate first-bad-address discovery for mismatched tags, tag print formatting, allocation-size fallback, and stack-address reporting.
