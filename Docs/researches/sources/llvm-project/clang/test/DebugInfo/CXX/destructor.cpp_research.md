# Research: sources/llvm-project/clang/test/DebugInfo/CXX/destructor.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/destructor.cpp`
Purpose: regression that destructor cleanup for a local object after a conditional block has a line-table entry on the source line where the scope ends. Key symbols are `B`, `fn(B)`, global `i`, and `foo`. Integration is cleanup-placement line attribution.
