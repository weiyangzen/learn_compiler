# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ctor2.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor2.cpp`
Purpose: assembly-level regression that explicit constructors are marked appropriately in emitted debug info/asm. Key symbol is `explicit MyClass(int)` and global `MyClass m(1);`. Study note: this is old-style coverage via grep rather than structured IR checks.
