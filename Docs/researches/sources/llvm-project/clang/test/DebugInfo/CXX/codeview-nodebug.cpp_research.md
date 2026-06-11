# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nodebug.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nodebug.cpp`
Purpose: checks `__attribute__((nodebug))` suppresses typedef debug info inside a class under CodeView. Key symbols are macro `NODEBUG`, `t1::t2`, and local `v1`. Integration is nodebug filtering during type-member emission.
