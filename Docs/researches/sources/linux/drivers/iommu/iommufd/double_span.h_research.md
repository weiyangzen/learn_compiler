# Research: sources/linux/drivers/iommu/iommufd/double_span.h

## Purpose
This header declares an iterator over the union of two interval trees. IOMMUFD uses it to scan IOVA space while considering two kinds of occupied ranges, such as reserved ranges and mapped areas.

## Important APIs and Data Structures
- `struct interval_tree_double_span_iter`: holds two interval-tree roots, two span iterators, start/last fields for holes or used spans, and `is_used` state.
- `interval_tree_double_span_iter_first()`: initializes iteration across two trees over a requested index range.
- `interval_tree_double_span_iter_next()`: advances to the next span.
- `interval_tree_double_span_iter_update()`: updates the public span state from the underlying iterators.
- `interval_tree_double_span_iter_done()`: tests for completion.
- `interval_tree_for_each_double_span(...)`: loop macro wrapping first/done/next.

## Control Flow
The macro initializes the iterator for two `rb_root_cached` interval trees and then repeatedly advances until `is_used == -1`. Spans report holes with `is_used == 0`, used ranges from the first tree with `is_used == 1`, and used ranges from the second tree with `is_used == 2`. The first tree takes priority when both trees cover a range.

## Dependencies
The header depends on `<linux/interval_tree.h>` and on implementation definitions elsewhere in the IOMMUFD sources. In this work item, `io_pagetable.c` includes it and uses the iterator during automatic IOVA allocation.

## Integration Points
`iopt_alloc_iova()` uses `interval_tree_for_each_double_span()` to find holes that are not in either the reserved IOVA tree or the mapped-area tree, within ranges allowed by the allowed IOVA tree. This makes allocation policy depend on both device/domain reservations and existing IOAS mappings.

## Risks
The iterator contract is subtle because it merges two interval-tree views while suppressing repeated equivalent span states. Priority of the first tree must match caller assumptions. Off-by-one errors in span starts/ends would affect IOVA allocation correctness and could allow overlapping mappings or false `-ENOSPC`.

## Test and Build Signals
Build coverage comes from users including the header and linking the iterator implementation. Runtime signals include automatic IOVA allocation avoiding both reserved regions and existing mappings, especially when allowed regions, reservations, and mapped areas overlap.
