# Research: sources/linux/drivers/iommu/generic_pt/pt_iter.h

## Purpose
This header implements generic page-table range construction, index arithmetic, iteration, descent, and page-size selection for radix page tables.

## Important APIs/Data Structures
Core APIs include `pt_check_range()`, `pt_index_to_va()`, `for_each_pt_level_entry`, `pt_load_single_entry()`, `pt_top_range()`, `pt_all_range()`, `pt_upper_range()`, `pt_make_range()`, `pt_init()`, `pt_descend()`, `pt_walk_range()`, `pt_walk_descend()`, `pt_range_slice()`, `pt_top_memsize_lg2()`, `pt_compute_best_pgsize()`, `pt_pgsz_count()`, and `PT_MAKE_LEVELS()`.

## Control Flow
Walkers start from a `pt_range`, initialize a `pt_state` at the top table, iterate entries with lazy VA updates, and recurse through table entries via caller-supplied functions. `PT_MAKE_LEVELS()` generates per-level wrappers so compilers see constant levels and can optimize format arithmetic. Page-size helpers choose the largest supported mapping compatible with VA/OA alignment and range length.

## Dependencies
It depends on `pt_common.h`, Linux errno, format-provided geometry helpers, and log2 arithmetic from `pt_defs.h`.

## Integration Points
`iommu_pt.h` uses these iterators for iova-to-phys, map, unmap, dirty tracking, table collection, and top growth. KUnit uses the same walkers for direct table introspection.

## Risks
Range semantics mix half-open conceptual language with inclusive `last_va` storage; callers must construct ranges carefully. Sign-extension, full-VA, dynamic-top, and contiguous entries all add edge cases to index and VA calculations.

## Test/Build Signals
KUnit tests cover bitops, best page-size calculation, level walking, dynamic top growth, and map/unmap behavior. Debug builds enable `PT_WARN_ON` checks for impossible iterator states.
