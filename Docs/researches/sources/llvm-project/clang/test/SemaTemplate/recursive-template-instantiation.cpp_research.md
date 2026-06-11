# Research: sources/llvm-project/clang/test/SemaTemplate/recursive-template-instantiation.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/recursive-template-instantiation.cpp`
Checks recursive function template instantiation diagnostics where overload resolution eventually fails. `f(T* t) { f(*t); }` on `int****` unwinds until `f(int)` is missing, and notes must show the recursive request chain. Integration role is clear recursion reporting outside template-depth-limit machinery.
