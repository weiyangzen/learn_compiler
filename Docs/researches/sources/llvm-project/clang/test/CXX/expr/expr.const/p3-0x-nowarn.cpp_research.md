# Research: sources/llvm-project/clang/test/CXX/expr/expr.const/p3-0x-nowarn.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p3-0x-nowarn.cpp`
- Single acceptance test ensuring a large hexadecimal case label (`0x80000001`) does not warn when `-Wno-c++11-narrowing` is active.
- The only symbol is `f(int)`. Integration role is diagnostic suppression regression coverage, not semantics breadth.
