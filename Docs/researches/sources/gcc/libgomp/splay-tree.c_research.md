# Research: sources/gcc/libgomp/splay-tree.c

## Purpose
This file contains libgomp's generic inlined-data splay-tree implementation. It is used as a reusable template by other runtime components that need ordered lookup/update without separate key allocations.

## Important APIs/Data Structures
- Rotations: `rotate_left`, `rotate_right`.
- Core rebalancing: `splay_tree_splay`.
- Public tree operations:
  - `splay_tree_insert`
  - `splay_tree_remove`
  - `splay_tree_lookup_node`
  - `splay_tree_lookup`
  - `splay_tree_foreach`
  - `splay_tree_foreach_lazy`
- The actual node, key, tree, and comparator types are provided by includers through macros and typedefs from `splay-tree.h`.

## Control Flow
- `splay_tree_splay` repeatedly compares the target key with the root and performs single or double rotations until the key is at the root or the search can go no farther.
- `splay_tree_insert` splays around the new key, rejects duplicates with `gomp_fatal`, and installs the new node at the root while preserving the split subtrees on the appropriate sides.
- `splay_tree_remove` splays around the target key, then if the root matches, promotes either the left or right subtree and stitches the remaining subtree back in.
- Lookup operations first splay around the key so hot keys move toward the root; `lookup_node` returns the node while `lookup` returns the embedded key.
- `splay_tree_foreach_internal` traverses pre-order and calls the visitor for every node.
- `splay_tree_foreach_internal_lazy` is similar but stops early when the callback returns nonzero, enabling first-match scans.

## Dependencies
- `libgomp.h` for `gomp_fatal` and visibility attributes when not building static inline variants.
- `splay-tree.h` supplies macro-renamed types, declarations, and inclusion protocol.
- A caller-defined `splay_compare` function determines ordering.

## Integration Points
- Included indirectly through `splay-tree.h` by components such as `priority_queue` and `simple-allocator`, often with different prefixes.
- Supports both header-only static usage and prefixed out-of-line instantiation depending on macros like `splay_tree_static`, `splay_tree_prefix`, and `splay_tree_c`.
- Its behavior shapes higher-level runtime components that depend on root-splaying side effects after lookup/insert/remove.

## Risks
- Duplicate inserts are fatal, so callers must enforce uniqueness.
- Removal does not free nodes; ownership stays with the embedding subsystem.
- Traversals are recursive, which is simple but can grow stack usage with deeper trees.
- Because lookup splays as a side effect, callers must expect tree shape to change after read operations.

## Test/Build Signals
- The template is sensitive to macro setup; incorrect prefix/type/comparator definitions usually fail at compile time.
- `gomp_fatal("Duplicate node")` is a strong runtime signal for violated caller invariants.
- No standalone tests are present here; validation comes indirectly from all subsystems that instantiate and exercise the tree.
