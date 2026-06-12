# Research: sources/linux/mm/zpdesc.h

## Purpose

`zpdesc.h` defines `struct zpdesc`, the zsmalloc-specific descriptor overlay for the first `struct page` of zsmalloc storage. It gives zsmalloc named fields and helper conversions while preserving ABI-compatible layout with `struct page`.

## Important APIs/Data Structures

- `struct zpdesc`: overlays page fields with zsmalloc meanings: flags, migration list, movable ops slot, `next` or huge-object `handle`, owning `zspage`, `first_obj_offset`, and refcount.
- Layout checks: `ZPDESC_MATCH()` static asserts ensure each zpdesc field matches the intended `struct page` offset; `sizeof(struct zpdesc) <= sizeof(struct page)` prevents overlay expansion.
- Conversion helpers: `zpdesc_page()`, `zpdesc_folio()`, and `page_zpdesc()`.
- Lock/ref helpers: `zpdesc_lock()`, `zpdesc_trylock()`, `zpdesc_unlock()`, `zpdesc_wait_locked()`, `zpdesc_get()`, and `zpdesc_put()`.
- Memory and metadata helpers: `kmap_local_zpdesc()`, `zpdesc_pfn()`, `pfn_zpdesc()`, `__zpdesc_set_movable()`, `__zpdesc_set_zsmalloc()`, `zpdesc_zone()`, and `zpdesc_is_locked()`.

## Control Flow

There is no runtime control loop in this header. zsmalloc allocates pages, converts them to `zpdesc`, links them into zspages through `next`, marks first descriptors via page flags, and uses the conversion helpers when interacting with generic folio, migration, mapping, zone, and kmap APIs.

## Dependencies

The header depends on `linux/migrate.h`, `linux/pagemap.h`, page/folio layout, `PageMovableOps`, `PageZsmalloc`, local kmap helpers, PFN conversion APIs, and zsmalloc's forward-declared `struct zspage`.

## Integration Points

`zsmalloc.c` is the direct consumer. Migration code sees the same memory as `struct page` and uses fields overlaid by `movable_ops`, `lru`, locking, and refcount. Zone accounting and kmap operations are delegated back through page/folio helpers.

## Risks

The overlay is fragile: adding or resizing fields can overlap `struct page` data, especially memcg-related fields called out by the comment. The upper eight bits of `first_obj_offset` are reserved for `PGTY_zsmalloc`, so direct field access can corrupt page type bits. Incorrect conversion from non-head pages to `zpdesc` would misinterpret arbitrary `struct page` memory.

## Test/Build Signals

The strongest build signals are the static assertions in the header. Runtime signals come indirectly through zsmalloc allocation, migration, and compaction paths; page flag warnings around `PageZsmalloc`, page locking, or movable ops would point to zpdesc misuse.
