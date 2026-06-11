# Research: sources/llvm-project/clang/test/DebugInfo/CXX/Inputs/class-limited.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/Inputs/class-limited.cpp`
Purpose: helper test source for limited-debug-info behavior around full definitions versus forward declarations. Key cases are namespaces `PR14467`, `test1`, `test2`, with struct `foo` sometimes required complete and sometimes only forward-declared. Integration is selective type completion under limited DI.
