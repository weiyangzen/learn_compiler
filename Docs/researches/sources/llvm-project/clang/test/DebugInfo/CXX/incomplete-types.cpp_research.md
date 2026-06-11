# Research: sources/llvm-project/clang/test/DebugInfo/CXX/incomplete-types.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/incomplete-types.cpp`
Purpose: checks `-gomit-unreferenced-methods` yields a class definition with empty `elements` when methods are mostly unused. Key symbols are `t1::f1/f2` and out-of-line `f1`. Integration is type skeleton emission under method omission policies.
