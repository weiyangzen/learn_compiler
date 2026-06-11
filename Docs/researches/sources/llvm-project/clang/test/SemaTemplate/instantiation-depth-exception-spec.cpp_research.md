# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-exception-spec.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-exception-spec.cpp`
Checks recursion-depth limiting inside exception specifications. `X<N>::go` has `noexcept(noexcept(X<N+1>::go(a)))`, driven under C++11 exceptions with `-ftemplate-depth=16`; diagnostics must mention exception-spec instantiation. Integration role is targeted coverage for a non-body instantiation path that used to recurse differently than normal substitution.
