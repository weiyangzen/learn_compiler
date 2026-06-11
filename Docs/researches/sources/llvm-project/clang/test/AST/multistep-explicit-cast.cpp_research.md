# Research: sources/llvm-project/clang/test/AST/multistep-explicit-cast.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast.cpp`
C++ counterpart of the prior C test, expanded to `CStyleCastExpr`, `CXXStaticCastExpr`, and `CXXFunctionalCastExpr` plus type aliases. The notable detail is that the outer explicit cast nodes dump as `<NoOp>` while the real narrowing work appears in nested `ImplicitCastExpr <IntegralCast>` nodes flagged `part_of_explicit_cast`; this is easy to regress if AST dump formatting or cast classification changes.
