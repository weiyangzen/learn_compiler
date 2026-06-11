# Research: sources/llvm-project/clang/test/DebugInfo/CXX/global.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/global.cpp`
Purpose: ensures repeated references to the same namespace-scope constant produce only one global debug entry. Key symbols are `ns::cnst` and `f1()`. Integration is global-constant dedup in compile-unit metadata.
