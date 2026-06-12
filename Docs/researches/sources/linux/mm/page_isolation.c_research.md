# Research: sources/linux/mm/page_isolation.c

## Purpose
`page_isolation.c` marks pageblock ranges as `MIGRATE_ISOLATE`, verifies whether pages in the range are movable/free, and undoes isolation. It supports memory hot-remove, CMA/contiguous allocation, and callers that must keep the buddy allocator from reusing selected PFNs.

## Important APIs and Data Structures
- `page_is_unmovable()` classifies reserved, huge, compound, LRU, movable-ops, poisoned, and offline pages for a requested `pb_isolate_mode`.
- `start_isolate_page_range()` isolates pageblock-aligned coverage for a PFN range.
- `undo_isolate_page_range()` restores isolated pageblocks.
- `test_pages_isolated()` verifies that a range is isolated and free enough for the caller's mode.
- Internal helpers include `has_unmovable_pages()`, `set_migratetype_isolate()`, `unset_migratetype_isolate()`, and `isolate_single_pageblock()`.

## Control Flow
Isolation starts with boundary pageblocks because large free or in-use pages may straddle the requested range. Each pageblock is checked for unmovable pages under the zone lock, moved to isolated free lists, and counted in `zone->nr_isolate_pageblock`. If a later pageblock fails, earlier work is unwound. Unisolation reverses the migratetype, handles large buddy pages that need temporary isolation to merge correctly, and decrements the zone isolate count. Testing waits for deferred hugetlb frees, validates pageblock migratetypes, then scans under the zone lock for buddy, HWPoison, or accepted offline pages.

## Dependencies
The implementation depends on pageblock flags, buddy allocator internals, zone locks, hugetlb migration support, memory hotplug semantics, page owner dump support, migration/movable page classification, and page isolation tracepoints.

## Integration Points
Callers in memory offlining and contiguous allocation use `start_isolate_page_range()`, migrate or free pages, then use `test_pages_isolated()` before final removal/allocation. Tracepoint `trace_test_pages_isolated()` exposes isolation failures.

## Risks
There is no high-level serialization against overlapping isolation attempts; callers can race and receive `-EBUSY`. PCP lists can still temporarily contain pages from isolated pageblocks unless callers drain or disable PCP lists. Compound pages crossing pageblock boundaries are subtle and can fail isolation. Some memory-offline checks intentionally allow false negatives, deferring final failure to actual migration/removal.

## Test/Build Signals
Build coverage depends on memory hotplug, hugetlb, migration, and trace event support. Runtime signals include `-EBUSY` from isolation/test calls, dumped unmovable pages during memory offline, VM warnings for unexpected LRU/movable compound pages, and `test_pages_isolated` trace events.
