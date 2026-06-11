# Research: sources/llvm-project/clang/test/FixIt/fixit-cxx1y-compat.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-cxx1y-compat.cpp`
Purpose: tests C++14 compatibility warning that `constexpr` non-static members stop being implicitly `const`. Symbols/config: `struct S`, overloaded `f`; `-std=c++11` plus fixit recompile under C++11/C++1y. Deps/integration: semantic warning plus source rewrite. Risks/study: overloaded declaration pairing means the fix-it must target only the `constexpr` overload.
