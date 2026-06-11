# Research: sources/llvm-project/clang/test/SemaTemplate/nested-linkage.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-linkage.cpp`
Tiny no-diagnostic test for nested linkage specifications around templates: `extern "C" { extern "C++" { template<class C> C x(); } }`. Integration role is parser/AST sanity for linkage nesting with templates.
