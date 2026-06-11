# Research: sources/llvm-project/llvm/include/llvm/ADT/ilist_iterator.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ilist_iterator.h`
Purpose: bidirectional intrusive-list iterators, with an alternate form that carries two extra inclusion bits for debug-info-sensitive ranges. Key types are `ilist_iterator`, `ilist_iterator_w_bits`, `IteratorTraits`, `iterator_parent_access`, and `simplify_type` specializations that let iterators participate in `isa`/`cast` flows. Dependencies are `ilist_node.h` and standard iterator traits. Risks/study notes: dereferencing a sentinel is assertion-guarded, explicit forward/reverse conversion follows `std::reverse_iterator`-style boundary semantics that are easy to misuse, and `ilist_iterator_w_bits` equality ignores the extra bits because they are range metadata, not position identity.
