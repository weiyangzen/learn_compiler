# Research: sources/llvm-project/clang/test/DebugInfo/CXX/inline-dllexport-member.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/inline-dllexport-member.cpp`
Purpose: verifies inline `dllexport` static data members get global debug info. Key symbol is `s::ui`. Integration is Windows linkage/export semantics feeding `DIGlobalVariable`.
