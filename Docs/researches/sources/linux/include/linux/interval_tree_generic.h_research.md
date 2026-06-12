# Research: sources/linux/include/linux/interval_tree_generic.h

## Purpose
This header provides the macro template used to generate type-specific interval tree implementations over augmented cached rbtrees. It lets subsystems define interval trees with custom node types, endpoint types, field names, linkage, visibility, and function prefixes.

## Important APIs/Data Structures
The central macro is `INTERVAL_TREE_DEFINE(ITSTRUCT, ITRB, ITTYPE, ITSUBTREE, ITSTART, ITLAST, ITSTATIC, ITPREFIX)`. It emits augmented rbtree callbacks via `RB_DECLARE_CALLBACKS_MAX()` and creates prefixed `_insert`, `_remove`, `_subtree_search`, `_iter_first`, and `_iter_next` functions. The generated implementation relies on a node rb field, start accessor, last accessor, and per-node subtree maximum field.

## Control Flow
Generated insertion walks down from `root->rb_root.rb_node`, updates ancestor subtree maxima when the inserted interval's last endpoint is larger, links the node, and invokes `rb_insert_augmented_cached()`. Removal calls `rb_erase_augmented_cached()`. Querying first rejects empty or globally non-overlapping trees through root maximum and leftmost start fast paths, then enters subtree search. Iteration after a match searches the right subtree if its augmented maximum can satisfy the lower bound, otherwise climbs ancestors until a possible successor is found.

## Dependencies
The header depends on `linux/rbtree_augmented.h`. It assumes the generated node type embeds an `rb_node`, has a writable augmented endpoint field, and that `ITSTART()` and `ITLAST()` are valid expressions for the node pointer.

## Integration Points
`interval_tree.h` is the generic unsigned long user of this macro. Other subsystems can use it when their interval endpoints have different types or their node layout cannot use `struct interval_tree_node`.

## Risks
The macro emits code into the includer, so prefix collisions or mismatched static/export visibility can cause duplicate symbols. Incorrect accessors or subtree field selection break the augmented invariant. Since ranges are inclusive, callers must consistently preserve `start <= last`.

## Test/Build Signals
Compile-time macro expansion is the first signal: generated functions must type-check for the chosen node and endpoint type. Runtime tests should compare query results with a simple linear interval scan across insertion orders, removals, exact boundary overlaps, and non-overlapping fast paths.
