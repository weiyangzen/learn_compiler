# Research: sources/llvm-project/llvm/include/llvm/ADT/simple_ilist.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/simple_ilist.h`
Purpose: non-owning intrusive doubly linked list for nodes derived from `ilist_node`. Important operations are sentinel-based `begin`/`end`, `insert`, `remove`, `erase`, disposer-based deletion helpers, `splice`, `merge`, and recursive `sort`; the container inherits its low-level mutation logic from `ilist_base`. Dependencies are the `ilist_*` support headers and `Compiler.h`. Risks/study notes: `size()` is linear, `clear()` just resets the sentinel and leaves nodes alive, `erase(range)` assumes a valid contiguous range, and merge/sort mutate node linkage in place rather than copying values.
