# Research: sources/linux/include/linux/interval_tree.h

## Purpose
This header exposes the generic Linux interval tree API for storing inclusive unsigned long ranges in an augmented cached rbtree. It supports insertion, removal, overlap queries, and a span iterator that classifies a requested range into used and hole spans.

## Important APIs/Data Structures
`struct interval_tree_node` embeds an `rb_node`, inclusive `start` and `last` endpoints, and `__subtree_last`, the augmented maximum endpoint in the subtree. The main functions are `interval_tree_insert()`, `interval_tree_remove()`, `interval_tree_subtree_search()`, `interval_tree_iter_first()`, and `interval_tree_iter_next()`. `struct interval_tree_span_iter` tracks adjacent used and hole spans and exposes `start_hole`/`last_hole` or `start_used`/`last_used` depending on `is_hole`. `interval_tree_for_each_span()` wraps span iteration.

## Control Flow
Callers maintain a `struct rb_root_cached`. Nodes are inserted and removed through the exported functions, which maintain the augmented endpoint information. Overlap scans start with `interval_tree_iter_first(root, start, last)` and continue with `interval_tree_iter_next(node, start, last)`. Span iteration starts with `interval_tree_span_iter_first()`, optionally jumps forward with `interval_tree_span_iter_advance()`, and proceeds with `interval_tree_span_iter_next()` until `interval_tree_span_iter_done()` reports `is_hole == -1`.

## Dependencies
The header depends directly on `linux/rbtree.h`. The implementation of the exported functions is outside this file, while the generic macro machinery that likely generates those functions is in `interval_tree_generic.h`.

## Integration Points
Kernel subsystems that track mapped, allocated, locked, or otherwise occupied address ranges can use this API without defining a custom augmented rbtree. The span iterator is particularly useful when a caller needs both occupied ranges and gaps over a fixed query interval.

## Risks
Ranges are inclusive, so endpoint calculations must avoid off-by-one errors and unsigned long overflow. Callers must provide their own locking around the rbtree. Nodes must not be modified while linked unless removed and reinserted, because `__subtree_last` and rbtree ordering would become stale.

## Test/Build Signals
Build success validates the exported declarations and span iterator macro expansion. Functional tests should cover empty trees, adjacent ranges, overlapping ranges, first/last endpoint boundaries, and span iteration that alternates between holes and used coverage.
