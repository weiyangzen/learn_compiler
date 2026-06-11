# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-noreturn.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-noreturn.cpp`
Minimal attribute test that `[[noreturn]]` on `f()` becomes an IR `noreturn` function attribute. The only dependency is `g()`; the risk is attribute loss on the C++11 spelling path.
