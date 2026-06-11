# Research: sources/llvm-project/clang/test/SemaCXX/crash-GH173943.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-GH173943.cpp`
Purpose: recovery test for C++98/03 parsing of explicit object parameter syntax and `constexpr`. The declaration of `f(this auto& self)` should trigger multiple legacy-mode diagnostics yet still leave a usable candidate note for `f();` in `g()`. Integration role is robust recovery from modern syntax in old language modes.
