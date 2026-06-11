# Research: sources/llvm-project/llvm/include/llvm/ADT/ilist_node.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ilist_node.h`
Purpose: typed intrusive-list node support with compile-time options for tags, sentinel tracking, iterator-bit support, and parent access. Important symbols are `ilist_node_impl`, public `ilist_node`, `ilist_sentinel`, `ilist_node_with_parent`, and the `NodeAccess`/`SpecificNodeAccess` friends that bridge private node internals to list/iterator implementations. Dependencies are `ilist_node_base.h` and `ilist_node_options.h`. Risks/study notes: node/list option sets must match exactly for safe integration, parent pointers are only storage plus accessors here and are not automatically maintained in general, and `isSentinel()` exists only when sentinel tracking is made explicit.
