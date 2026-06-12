# Research: sources/linux/lib/interval_tree.c

## Purpose

This file instantiates the generic red-black interval tree implementation for `struct interval_tree_node` and optionally provides span iteration over used and hole ranges. It is the common interval-tree library used by kernel code that needs overlap queries over unsigned long ranges.

## Important APIs/Data Structures

- `INTERVAL_TREE_DEFINE()` generates `interval_tree_insert`, `interval_tree_remove`, `interval_tree_subtree_search`, `interval_tree_iter_first`, and `interval_tree_iter_next` for `struct interval_tree_node`.
- `START(node)` maps to `node->start`; `LAST(node)` maps to `node->last`; `__subtree_last` caches subtree maximum endpoint.
- Under `CONFIG_INTERVAL_TREE_SPAN_ITER`, `struct interval_tree_span_iter` tracks `first_index`, `last_index`, two node pointers, hole/used range fields, and `is_hole`.
- Span APIs are `interval_tree_span_iter_first()`, `interval_tree_span_iter_next()`, and `interval_tree_span_iter_advance()`.

## Control Flow

The generic macro supplies normal insert/remove/search/iteration operations. Span iteration starts by finding the first interval intersecting the requested range. If none exists, the entire range is a hole. If the first interval starts after the requested start, the first result is a leading hole and helper logic precomputes the next contiguous used span. Otherwise the first result is a used span clipped to `first_index`. The helper `interval_tree_span_iter_next_gap()` advances through adjacent or overlapping intervals to form one contiguous used span and leaves `nodes[1]` at the next disjoint interval. `interval_tree_span_iter_next()` alternates between hole and used ranges until both node pointers are exhausted. `interval_tree_span_iter_advance()` fast-forwards within the current span when possible and otherwise restarts from the new index.

## Dependencies

- Depends on `<linux/interval_tree.h>` and `<linux/interval_tree_generic.h>` for node definitions, iterator state, and macro implementation.
- Uses cached RB roots through `struct rb_root_cached`.
- Exports GPL symbols for the generated interval tree and optional span-iterator functions.

## Integration Points

- Callers store `struct interval_tree_node` in their own objects and use the exported insert/remove/search APIs against an RB root.
- Span iteration is useful for consumers that need both occupied intervals and gaps over a bounded range.
- `interval_tree_test.c` exercises both overlap iteration and optional span iteration.

## Risks

- Intervals are assumed to use inclusive `start` and `last` endpoints; off-by-one errors at adjacency boundaries are easy for callers.
- Span iteration merges overlapping and exactly adjacent intervals by checking `last >= start` or `last + 1 == start`; `last + 1` can wrap at `ULONG_MAX`, so the requested `last_index` bounds matter.
- `interval_tree_span_iter_advance()` relies on union aliasing between hole and used fields in the iterator structure, as noted in the source comment.
- No locking is performed; callers must synchronize tree mutation and iteration.

## Test/Build Signals

- `CONFIG_INTERVAL_TREE_SPAN_ITER` controls whether span APIs are built.
- Exported symbols validate integration for users and modules.
- The paired `interval_tree_test.c` module provides performance and correctness checks for insertion/removal, overlap iteration, and optional span iteration.
