# Research: sources/llvm-project/clang/test/SemaCXX/ctad-copy-init-list-narrowing.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ctad-copy-init-list-narrowing.cpp`
Purpose: regression for class template argument deduction combined with nested `initializer_list` construction and narrowing checks. The custom `std::pair` / `std::map` scaffolding isolates that narrowing must still be diagnosed at the first relevant list-initialization layer, even when CTAD succeeds. Integration role is the interaction of deduction guides, aggregate-like list construction, and narrowing diagnostics.
