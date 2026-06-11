# Research: sources/llvm-project/llvm/include/llvm/ADT/ilist.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ilist.h`
Purpose: intrusive list with optional ownership and callbacks layered on top of `simple_ilist`. Important pieces are `ilist_alloc_traits`, `ilist_noalloc_traits`, `ilist_callback_traits`, `ilist_traits`, `iplist_impl`, and the public `iplist`/`ilist` aliases; `erase` deletes through traits, while `remove` unlinks without deleting. Dependencies center on `simple_ilist` plus trait composition. Risks/study notes: default ownership uses `delete`, `insert(where, const_reference)` heap-allocates a copy, `swap()` is intentionally unusable here (`assert(0)`), and callback correctness during transfer/merge is a major integration concern.
