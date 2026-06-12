# Research: sources/linux/include/linux/ns/nstree_types.h

## Purpose
`nstree_types.h` defines the storage primitives used to organize namespaces in searchable and iterable trees. It separates tree data types from the higher-level namespace logic in `nstree.h` and `ns_common.h`.

## Important APIs/Data Structures
- `struct ns_tree_root` contains an `rb_root` for lookup and a `list_head` for ordered iteration.
- `struct ns_tree_node` contains an `rb_node` and a list entry for one namespace's position in one tree.
- `struct ns_tree` stores a namespace ID, active reference counter, global/per-type/owner tree nodes, and a root for namespaces owned by this namespace.

## Control Flow
There is no runtime control flow in the type header. Higher-level code initializes roots and nodes, inserts tree nodes into red-black trees, and keeps the list entries synchronized with rbtree order.

## Dependencies
The header depends on `linux/rbtree.h` and `linux/list.h`. It is included by `ns_common_types.h` and `nstree.h`.

## Integration Points
Every `struct ns_common` overlays this tree storage with its RCU teardown storage. Namespace lookup and listing code use the rbtree for keyed lookup and the list for sequential enumeration.

## Risks
Each namespace has multiple tree nodes, so using the wrong node for a tree corrupts ordering or ownership relationships. The list and rbtree must be updated together. The union in `struct ns_common` means tree storage cannot be used after teardown switches to RCU freeing.

## Test/Build Signals
Tree tests should verify insert, delete, lookup, and ordered iteration for unified, per-type, and owner trees. Debug builds should catch `RB_EMPTY_NODE` misuse and list corruption during namespace lifecycle transitions.
