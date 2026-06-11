# Research: sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type.cpp`
Older-style counterpart using `__typeof__`, plus dependent array sizes and vector types. It checks equivalence of different spellings of the same dependent expression, commutative array bounds `N+M` vs `M+N`, ext-vector typedef reuse, and that different literal suffixes stay distinct in type canonicalization. Integration-wise this is a canonical type and redeclaration regression suite.
