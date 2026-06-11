# Research: sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type-0x.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type-0x.cpp`
This checks canonicalization of dependent expression types in C++11 using `decltype` and `sizeof...`. The `f0` overload set ensures syntactic variants like `f(N,x)` and `(f)(N,x)` canonicalize the same, while `f1` ensures `sizeof...(T)` and `sizeof...(U)` lead to redeclaration when otherwise equivalent. Integration role is redeclaration matching for dependent expression-based types.
