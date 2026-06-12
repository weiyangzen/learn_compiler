# Research: sources/gcc/libitm/aatree.h

## Purpose
Declares the libitm AA-tree template hierarchy, exposing a small balanced-tree abstraction parameterized by key type and optional payload type.

## Important APIs/Data Structures
Important types are `aa_node_base`, `aa_node_key<KEY>`, `aa_node<KEY, DATA>`, `aa_tree_key<KEY>`, and `aa_tree<KEY, DATA>`. `aa_node_base` stores child links and node level, exports `skew`, `split`, and `decrease_level`, and overloads `operator new/delete` to use `xmalloc` and `free`. `aa_tree_key` offers `find`, `insert`, and `erase` at the key-node level, while `aa_tree` adds typed payload access plus `clear`, `traverse`, and `remove`.

## Control Flow
The header mixes declarations with small template definitions. `aa_tree::find`, `insert`, `erase`, `remove`, `clear`, and `traverse` are thin wrappers around the base key-tree operations. `clear_1` and `traverse_1` recurse over the tree and stop on the shared nil sentinel by checking `is_nil()`. The full balancing/search logic is defined in `aatree.cc`.

## Dependencies
The header sits inside `namespace GTM HIDDEN` and expects `xmalloc`, `free`, `uintptr_t`, and related runtime definitions to be available through the including environment, typically `libitm_i.h`.

## Integration Points
This interface is the reusable declaration layer for the AA tree compiled in `aatree.cc`. It is part of the libitm runtime source list in both build files.

## Risks
Because the header overloads allocation to use `xmalloc`, any tree node allocation failure aborts the process. `clear_1` and `traverse_1` are recursive, unlike some of libiberty's non-recursive tree helpers, so extremely deep trees would use call stack. The API does not advertise any duplicate-key policy even though `aatree.cc` currently permits duplicates.

## Test/Build Signals
Build signals come from both `libitm` makefiles, which compile `aatree.cc` and therefore implicitly consume this header. There is no separate unit test in the provided list.
