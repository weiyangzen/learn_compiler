# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.c

## Purpose
This file implements Cisco usNIC UIOM interval accounting on top of the Linux generic interval tree. It tracks address ranges with reference counts and flags so caller code can insert pinned regions, remove them, and compute which subranges of a requested span are not already covered with matching attributes.

## Important APIs/Data Structures
The public APIs are `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `usnic_uiom_get_intervals_diff()`, and `usnic_uiom_put_interval_set()`. The main data structure is `struct usnic_uiom_interval_node`, defined in the companion header, with RB-tree links, a list link used for temporary sorted sets, `[start,last]`, `__subtree_last`, `ref_cnt`, and `flags`. `INTERVAL_TREE_DEFINE()` generates the tree insert/remove/iteration functions.

## Control Flow
`find_intervals_intersection_sorted()` collects overlapping tree nodes and sorts them by start address. Insert walks overlapping intervals, splits left/right fragments when needed, creates replacement nodes with incremented refcounts and ORed flags for overlaps, removes old nodes, and inserts the replacements. Diff walks sorted intersections using a pivot and emits uncovered or flag-mismatched ranges. Remove iterates overlapping nodes, decrements refcounts, lists zero-ref nodes in `removed`, and removes those from the tree.

## Dependencies
It depends on `linux/interval_tree_generic.h`, RB trees, lists, `list_sort()`, and atomic-context allocations via `GFP_ATOMIC`. It uses usNIC allocation helpers such as `kzalloc_obj()`.

## Integration Points
The header exposes generated interval-tree helpers plus higher-level insert/remove/diff routines to UIOM memory registration code. Callers own synchronization around the `rb_root_cached` and must free returned interval lists with `usnic_uiom_put_interval_set()` or their own cleanup path.

## Risks
Temporary lists reuse each node's `link`; callers must not concurrently hold nodes on other lists. Removal only decrements overlapping whole nodes and does not split partially removed intervals, so callers must pair it with exact interval granularity established by insertion/diff. Allocation uses `GFP_ATOMIC`, which can fail under pressure.

## Test/Build Signals
Build coverage comes from the usNIC driver object that includes this file. Useful tests would insert overlapping, adjacent, and disjoint intervals, verify flag-mask diff behavior, and assert that removal returns exactly zero-ref nodes without corrupting the interval tree.
