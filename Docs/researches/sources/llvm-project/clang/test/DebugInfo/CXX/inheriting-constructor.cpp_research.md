# Research: sources/llvm-project/clang/test/DebugInfo/CXX/inheriting-constructor.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/inheriting-constructor.cpp`
Purpose: checks debug info for synthesized inheriting constructors and the inlined base-constructor body. Key symbols are `A(int, ...)`, `B : A { using A::A; }`, and `foo()` constructing `B`. Integration is constructor synthesis plus inline-at location tracking.
