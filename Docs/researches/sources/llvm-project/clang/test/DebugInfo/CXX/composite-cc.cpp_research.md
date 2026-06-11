# Research: sources/llvm-project/clang/test/DebugInfo/CXX/composite-cc.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-cc.cpp`
Purpose: checks DI flags for pass-by-value vs pass-by-reference classification based on triviality and `trivial_abi`. Key symbols are `RefDtor`, `RefCopy`, `Podlike`, `Pod`, `Complex`, `Marked`. Study note: this is about debug ABI classification, not C++ ABI lowering itself.
