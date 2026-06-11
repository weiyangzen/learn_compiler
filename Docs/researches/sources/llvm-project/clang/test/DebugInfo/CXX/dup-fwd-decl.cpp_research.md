# Research: sources/llvm-project/clang/test/DebugInfo/CXX/dup-fwd-decl.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/dup-fwd-decl.cpp`
Purpose: regression that a nested type used through a pointer member does not get multiple forward declarations in standalone debug info. Key symbols are `Test`, nested `data`, pointer `reserved`, and global `t`. Integration is deduplication of nested-type DI nodes.
