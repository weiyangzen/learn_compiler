# Research: sources/linux/kernel/bpf/range_tree.c

## Purpose
This file implements a range tree used by BPF arena code to model contiguous free or allocated ranges, effectively acting as a sparse bitmap. It supports best-fit lookup, clearing ranges, setting ranges, testing whether a range is fully set, and destruction.

## Important APIs/Data Structures
Internal `struct range_node` stores an inclusive `[rn_start, rn_last]` interval, one interval-tree node, one size-sorted rb-tree node, and interval subtree metadata. Public APIs are `range_tree_init()`, `range_tree_destroy()`, `range_tree_find()`, `range_tree_clear()`, `range_tree_set()`, and `is_range_tree_set()`. `struct range_tree` lives in the header and holds cached roots for both trees.

## Control Flow
`range_tree_find()` searches the size-sorted tree for a best fitting interval at least as large as the requested length and returns its start. `range_tree_clear()` finds all intervals overlapping the target range and removes, shrinks, or splits nodes to clear the target bits. `range_tree_set()` first no-ops if the full range is already set, clears any partial overlaps, then merges with left and/or right adjacent ranges or allocates a new node. Destroy repeatedly removes all intervals from the interval tree and frees their nodes.

## Dependencies
The file depends on Linux generic interval-tree macros, cached rb-trees, BPF allocation wrappers `kmalloc_nolock()` and `kfree_nolock()`, and external locking by callers.

## Integration Points
BPF arena code uses this structure to track available slots: initialize, set the full available range, find a range, clear it on allocation, and set it again on free. The implementation deliberately does not lock internally.

## Risks
Callers must serialize access. `start + len - 1` can underflow or overflow if callers pass invalid lengths or ranges; the expected arena caller should bound inputs. Allocation failure during a split can leave earlier clear operations applied, so callers must handle `-ENOMEM` carefully. The size-sorted tree ordering is part of best-fit behavior and must stay synchronized with interval-tree insert/remove.

## Test/Build Signals
Build signals include interval-tree macro expansion and BPF nolock allocation helpers. Runtime tests should cover set/clear overlap cases, split and merge behavior, best-fit lookup, empty-tree `-ENOENT`, full-range checks, destruction, and externally locked concurrent arena use.
