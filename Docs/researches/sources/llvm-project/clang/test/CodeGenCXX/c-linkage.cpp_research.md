# Research: sources/llvm-project/clang/test/CodeGenCXX/c-linkage.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/c-linkage.cpp`
- Purpose: exercises C linkage mixed with C++ constructs.
- Key pieces: `extern "C"` namespace `N` with virtual method definition `X::f`, overloaded internal `test2_f`, `test2_use`, and `operator==` inside `extern "C"`.
- Integration / risks / study notes: checks that language linkage does not erase required C++ mangling for methods, overloads, and operators; useful for studying where C linkage stops applying.
