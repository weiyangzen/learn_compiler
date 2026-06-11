# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-nested.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-nested.cpp`
Perfectly nested version of the prior test: inner stores must carry both outer and inner access groups, while loop metadata uses the appropriate `parallel_accesses` set. Risk is under- or over-scoping alias metadata.
