# Research: sources/linux/drivers/gpu/drm/xe/xe_page_reclaim.h

## Purpose
`xe_page_reclaim.h` defines the GuC page reclaim list entry format, PRL state container, helper predicates, abort macro, reference helpers, and public page reclaim APIs.

## Important APIs/Data Structures
- `XE_PAGE_RECLAIM_MAX_ENTRIES` and `XE_PAGE_RECLAIM_LIST_MAX_SIZE` cap PRL size to one 4 KiB page.
- `struct xe_guc_page_reclaim_entry` packs validity, reclaim size order, and physical address low/high fields into one 64-bit word.
- `struct xe_page_reclaim_list` stores the entries pointer and entry count, with `XE_PAGE_RECLAIM_INVALID_LIST` as an unusable marker.
- Inline predicates distinguish new versus valid PRL state.
- `xe_page_reclaim_list_abort()` invalidates a PRL, increments GT stats, and logs an abort reason.
- `xe_page_reclaim_entries_get()` and `_put()` manage the backing page reference.

## Control Flow
Callers initialize a PRL, allocate entries, populate packed GuC entries, optionally abort/invalidate on errors, create a GGTT-backed PRL BO for GuC consumption, and release entries through refcount helpers. Completion handling is routed to `xe_guc_page_reclaim_done_handler()`.

## Dependencies
The header uses Linux kref/mm/slab/workqueue/bits/types helpers and forward-declares Xe TLB invalidation, tile, GT, GuC, and VMA types. It also relies on GT stats in the abort macro.

## Integration Points
Implemented by `xe_page_reclaim.c`. Used by TLB invalidation/VM paths that need to pass reclaim entries to GuC and tie them to invalidation fences.

## Risks
The packed entry bit layout is firmware ABI; changing fields or sizes would break GuC interpretation. The invalid/new distinction uses both pointer and count, so callers must use the provided init/invalidate helpers consistently. The abort macro evaluates GT and PRL arguments once, but still performs logging/stat side effects.

## Test/Build Signals
Compile coverage catches bitfield and type drift. Runtime validation comes from GuC reclaim completion, PRL allocation paths, and GT PRL abort counters.
