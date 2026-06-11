# Research: sources/llvm-project/clang/test/SemaTemplate/issue150.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/issue150.cpp`
Covers core issue 150 and related template-template-parameter default-argument substitution. Symbols include `IM`, `A<s>`, `X<Z,TT>`, `interval_set`, and `ZZZ`; dependencies are standard template-template parameter semantics with defaults. Integration role is regression coverage for reusing and partially replacing nested defaults inside TT parameters; risk is canonicalization/detail changes in TT matching.
