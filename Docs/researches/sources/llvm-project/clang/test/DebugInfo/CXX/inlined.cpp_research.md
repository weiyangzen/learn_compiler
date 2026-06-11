# Research: sources/llvm-project/clang/test/DebugInfo/CXX/inlined.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/inlined.cpp`
Purpose: regression that inlined base-constructor calls in member initializer chains still carry debug locations pointing at the right source column. Key symbols are `WithDtor`, `Base`, `Forward`, `A`, `B`, and their constructors. Integration is inline debug location attribution during ctor chaining.
