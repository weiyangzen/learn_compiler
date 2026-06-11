# Research: sources/llvm-project/clang/test/FixIt/fixit-nullability-declspec.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-nullability-declspec.cpp`
Purpose: tests moving nullability specifiers from pointee type onto pointer/function-pointer/block-pointer. Symbols/config: `_Nullable`, `_Nonnull`, `-fblocks`, `-Werror=nullability-declspec`. Deps/integration: attribute parsing in C++ with blocks enabled. Risks/study: similar spellings target different declarator shapes.
