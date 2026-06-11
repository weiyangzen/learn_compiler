# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-emit-dependent.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-emit-dependent.cpp`
Compile-only regression for module import plus dependent friend function emission: module `foo` defines `template <typename T> struct A { friend void f(A<T>) {} };`, then imported code calls `f(A<int>())`. Its role is to ensure dependent friend definitions from modules are instantiated/emitted correctly under the Microsoft ABI environment.
