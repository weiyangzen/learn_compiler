# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-friends.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-friends.cpp`
Extensive constrained-friend rules test. It covers non-template friend declarations with `requires`, friend function templates whose constraints depend on enclosing template parameters, redefinition behavior across distinct instantiations, libc++-style friend operators with dependent constraints, named-decl references inside constraints, NTTP-dependent friends, and several GitHub regressions around lambdas and pack-indexed constraints. Integration-wise this is the main Sema stress test for how constraint dependence affects friend identity; the biggest risk is either incorrectly merging distinct friends or spuriously redefining them.
