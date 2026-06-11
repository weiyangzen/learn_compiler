# Research: sources/llvm-project/clang/test/CodeGen/vector.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vector.cpp`
Purpose: checks C++ logical-not on vector operands. `test1` and `test2` confirm `!` becomes compare-to-zero followed by sign-extension into `int4`; risk is lowering `!` as bitwise negation or preserving boolean lanes instead of `int` lanes.
