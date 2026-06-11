# Research: sources/llvm-project/clang/test/SemaTemplate/alias-template-template-param.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-template-param.cpp`
Very small no-diagnostics test that an alias template used as a template-template parameter can still become a dependent template specialization after substitution. `C<D>` aliases `D<int>`, and `f(C<T::template U>)` ensures `D<int>` transforms correctly into `T::template U<int>`. Integration-wise this is about preserving dependency through alias substitution.
