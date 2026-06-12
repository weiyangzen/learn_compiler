# Research: sources/linux/tools/perf/util/rblist.c

## Purpose
`rblist.c` implements a generic cached red-black-tree list abstraction. It centralizes insertion, lookup, deletion, cleanup, and indexed traversal while delegating node comparison, creation, and destruction to callers.

## Important APIs/data structures
The implementation operates on `struct rblist`, which owns `struct rb_root_cached entries`, `nr_entries`, and callback pointers. Public functions are `rblist__init`, `rblist__exit`, `rblist__delete`, `rblist__add_node`, `rblist__remove_node`, `rblist__find`, `rblist__findnew`, and `rblist__entry`.

## Control flow
Insertion walks the tree using `node_cmp`, tracks whether the new node is leftmost, rejects duplicates with `-EEXIST`, creates a node with `node_new`, links it, inserts color information, and increments `nr_entries`. Lookup and find-or-create share `__rblist__findnew`. Removal erases from the cached rb tree, decrements the count, and calls `node_delete`. Exit walks from the cached first node, removing each node safely. Indexed lookup iterates in sorted order until the requested index.

## Dependencies
It depends on Linux rbtree APIs, standard errno values, allocation/free through users of callbacks, and `rblist.h`.

## Integration points
Perf subsystems use this when they need ordered unique collections but have custom node payloads. The abstraction is used by callers that embed `struct rb_node` in their own node structs.

## Risks
Callback contracts are strict: `node_cmp` must impose a stable ordering and `node_new` must return a node suitable for `rb_link_node`. `rblist__exit` assumes `node_delete` handles all payload cleanup. Indexed lookup is O(n). No synchronization is provided.

## Test/build signals
Tests should cover empty initialization, sorted insertion, duplicate rejection, find vs findnew behavior, leftmost cache correctness, removal count updates, full cleanup, and index-based traversal.
