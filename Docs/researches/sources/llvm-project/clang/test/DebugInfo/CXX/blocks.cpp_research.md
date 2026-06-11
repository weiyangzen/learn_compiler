# Research: sources/llvm-project/clang/test/DebugInfo/CXX/blocks.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/blocks.cpp`
Purpose: ensures byref copy/dispose helper functions for captured C++ objects in blocks get debug subprogram entries even in low-info modes. Key symbols are `__block A a` and the helper linkage names `__Block_byref_object_copy_` / `__Block_byref_object_dispose_`. Study note: this is mostly about runtime-generated helper visibility in DI.
