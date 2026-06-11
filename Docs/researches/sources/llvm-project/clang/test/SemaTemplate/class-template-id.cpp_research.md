# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-id.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-id.cpp`
Core class-template-id semantics test spanning default template arguments, NTTP expression equivalence, incomplete use without CTAD, and a malformed specialization. `A<int>`, `B<17+2>`, `N::C<int>`, and `Foo bar;` in different language modes verify both template-id identity and post-C++17 CTAD diagnostics. Integration role is parsing and type identity for class-template-ids across language versions.
