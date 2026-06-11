# Research: sources/llvm-project/clang/test/Analysis/cxx-crashes.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-crashes.cpp`
No-crash corpus for unusual C++ constructs: pointer comparisons, integer casts, conversion operators, reinterpret-cast reference tricks, VLA use in C++ mode, and compound array literals. The main integration role is broad Expr/Region coverage under `core`, `unix.Malloc`, and `debug.ExprInspection`, not specific diagnostics.
