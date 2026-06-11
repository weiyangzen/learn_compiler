# Research: sources/llvm-project/llvm/include/llvm/ADT/ilist_node_base.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ilist_node_base.h`
Purpose: minimal storage/layout layer for intrusive nodes, parameterized by sentinel tracking and optional parent pointer. Important pieces are `node_base_prevnext<..., false>`, `node_base_prevnext<..., true>`, `node_base_parent`, and `ilist_node_base`; the tracked form packs sentinel state into `Prev` via `PointerIntPair`. Integration role: this is ABI-relevant substrate beneath all `ilist` nodes. Risks/study notes: sentinel tracking depends on spare pointer bits and changes layout, parent storage is unconditional when enabled, and the explicit `LLVM_ABI` extern template for `ilist_node_base<true, void>` highlights that this type crosses library boundaries.
