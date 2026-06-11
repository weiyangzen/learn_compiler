# Research: sources/llvm-project/clang/test/DebugInfo/CXX/export_symbols.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/export_symbols.cpp`
Purpose: verifies `DIFlagExportSymbols` on anonymous inner classes whose members are exported into an enclosing class scope. Key symbol is `struct A { struct { int y; }; } a;`. Study note: this is niche but important for debugger symbol visibility on anonymous aggregates.
