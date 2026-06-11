# Research: sources/llvm-project/clang/test/DebugInfo/CXX/2007-01-02-UnboundedArray.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/2007-01-02-UnboundedArray.cpp`
Purpose: no-crash test for debug info with a struct containing a trailing unbounded array member. Key symbol is `struct Object { char buffer[]; };`. Integration is DWARF type emission for flexible-array-like C++ layouts.
