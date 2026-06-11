# Research: sources/llvm-project/clang/test/Tooling/clang-check-analyzer.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-analyzer.cpp`
Purpose: confirms `clang-check -analyze` works with assorted driver flags like `-flto` and `-no-integrated-as`. The only semantic content is a null dereference in `a(int*)`. Integration role is analyzer-driver compatibility.
