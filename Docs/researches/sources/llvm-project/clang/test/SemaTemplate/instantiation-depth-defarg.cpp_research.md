# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-defarg.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-defarg.cpp`
Validates template-depth limiting through recursive default function arguments. `S<N>::f(int n = S<N-1>::f())` plus explicit instantiations up to `S<2048>` depend on `-ftemplate-depth=128` and `-ftemplate-backtrace-limit=4`. Integration role is guarding Clang’s recursion cutoff and backtrace compression specifically for default-argument instantiation, not class inheritance.
