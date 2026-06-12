# Research: sources/linux/include/linux/page-isolation.h

## Purpose
Declares pageblock and page isolation helpers used by memory hotplug, CMA, alloc_contig_range, and migration.

## Important APIs/data structures
APIs include `start_isolate_page_range`, `undo_isolate_page_range`, `test_pages_isolated`, `set_migratetype_isolate`, `unset_migratetype_isolate`, and skip-isolation helpers. Flags such as `MEMORY_OFFLINE` and `REPORT_FAILURE` tune isolation behavior.

## Control flow
Callers mark pageblocks as isolated, migrate or free movable pages out of the range, test whether the range is isolated, and undo isolation on failure or after the operation completes.

## Dependencies
Depends on pageblock migratetype metadata, compaction/migration, memory hotplug, and zone/page allocator internals.

## Integration points
Integrates contiguous allocation, CMA, and memory offlining with the allocator's pageblock state machine.

## Risks
Isolation can fail when unmovable pages remain. Incorrect rollback leaves pageblocks unavailable to normal allocation or allows allocation into a range being offlined.

## Test/build signals
Build signals are MM hotplug/CMA code compiling with the prototypes. Runtime signals include successful `alloc_contig_range`, memory offline completion, and pageblocks returning to their prior migratetype.
