# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-typeof.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-typeof.cpp`
Checks that `__typeof(buffer)` is treated as potentially evaluated when needed in a lambda capturing a VLA-like array. Important pieces are `f(T n)`, `int buffer[n]`, and `__typeof(buffer) x` under `-std=c++11`; dependency is Clang’s C++ VLA extension and GNU `__typeof`. Integration role is ensuring template instantiation preserves constant-expression diagnostics through `typeof`; risk is behavior drift if `typeof` evaluation rules or lambda capture handling change.
