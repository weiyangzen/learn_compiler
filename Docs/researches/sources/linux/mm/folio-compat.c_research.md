# Research: sources/linux/mm/folio-compat.c

## Purpose

`folio-compat.c` provides out-of-line page-based compatibility wrappers around folio-native APIs. It preserves older `struct page` symbol entry points while steering implementation through folio helpers, reducing inline bloat in callers that have not yet been converted to folios.

## Important APIs/Data Structures

- `unlock_page()` maps to `folio_unlock(page_folio(page))`.
- `end_page_writeback()`, `wait_on_page_writeback()`, `set_page_writeback()`, and dirty/writeback helpers map page operations to folio writeback/dirty APIs.
- `mark_page_accessed()` maps page access aging to `folio_mark_accessed()`.
- `add_to_page_cache_lru()` inserts a page's folio through `filemap_add_folio()`.
- `pagecache_get_page()` wraps `__filemap_get_folio()` and returns the page at the requested index via `folio_file_page()`.

## Control Flow

Each wrapper converts the incoming `struct page *` to a `struct folio *` with `page_folio()` and immediately delegates to the corresponding folio API. `pagecache_get_page()` is the only wrapper with nontrivial return handling: it treats an `ERR_PTR()` folio as a `NULL` page result, otherwise returns the exact file page within the folio for the requested index.

## Dependencies

The file depends on folio APIs from pagemap, migration, rmap, swap, and internal MM headers. It also relies on page-cache helpers from `filemap.c`, writeback control structures, and exported folio operations.

## Integration Points

This file is a compatibility bridge for in-kernel callers and modules still using page-era APIs. Exported symbols preserve linkage for callers of older interfaces while allowing the main implementation to live in folio-native code.

## Risks

Wrappers assume that callers pass pages that belong to valid folios and that compound-page indexing is handled by `folio_file_page()` where necessary. Compatibility APIs can hide folio conversion work and prolong mixed page/folio call patterns. `pagecache_get_page()` intentionally collapses all `ERR_PTR()` lookup failures to `NULL`, matching legacy expectations but losing specific errno information.

## Test/Build Signals

The exported symbols should resolve for legacy callers during build and module linkage. Runtime behavior is primarily validated through the underlying folio implementations; this file adds little independent logic beyond conversion and return shaping.
