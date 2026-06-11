# Research: sources/llvm-project/clang/test/ASTMerge/inheritance/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/inheritance/test.cpp`
Harness that imports `A` and defines derived `B` forwarding to `A(_a)`. Expected-no-diagnostics means imported base constructors and inheritance relations must remain semantically usable.
