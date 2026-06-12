# Research: sources/linux/tools/perf/util/block-range.c

## Purpose
Maintains a global red-black tree of non-overlapping basic-block subranges. It splits and fills ranges so arbitrary branch target-to-branch-end spans can be represented precisely without overlapping nodes.

## Important APIs/Data Structures
Public APIs are `block_range__find()`, `block_range__create()`, and `block_range__coverage()`. The internal `block_ranges` singleton stores the tree root and total block count. Each `struct block_range` records inclusive start/end offsets, target/branch markers, coverage, entry/taken/pred counters, and a symbol pointer.

## Control Flow
`block_range__find()` searches the tree for an address contained in a node. `block_range__create()` searches for the start, creates a whole new node if no overlap exists, or splits existing nodes at the requested start/end. It fills holes between existing nodes, marks the first range as a target and the last range as a branch, increments the block count, and returns an iterator over the created/covered subranges. Debug builds assert ordering invariants after tree mutation. `block_range__coverage()` normalizes a range's coverage against its symbol's maximum branch coverage.

## Dependencies
It depends on Linux rbtree utilities, `annotate.h` for symbol annotation/branch coverage, and `assert.h` for debug invariants.

## Integration Points
Annotation code can call `block_range__create()` while processing branch spans, then iterate over the returned range list to update coverage and branch counters. Report formatting can call `block_range__coverage()` for normalized heat values.

## Risks
The tree is global and has no reset/free routine in this file, so lifecycle is controlled externally or process-scoped. Many paths allocate nodes mid-split; allocation failure returns a partially empty iterator and may leave earlier mutations in place. Inclusive end arithmetic requires care around zero and `end + 1`.

## Test/Build Signals
Build requires rbtree APIs and annotation branch fields. Useful tests should create disjoint, overlapping, nested, adjacent, and hole-filling ranges, then verify tree invariants, iterator bounds, and normalized coverage behavior with and without symbol data.
