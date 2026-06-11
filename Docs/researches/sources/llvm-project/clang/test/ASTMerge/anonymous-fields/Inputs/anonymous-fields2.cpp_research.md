# Research: sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields2.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields2.cpp`
Same base definition as the first input, plus `useA(A&)` accessing `a.f.foo` and `a.g.foo`. This forces imported anonymous field/member lookup to stay coherent after merge, not just the declarations themselves.
