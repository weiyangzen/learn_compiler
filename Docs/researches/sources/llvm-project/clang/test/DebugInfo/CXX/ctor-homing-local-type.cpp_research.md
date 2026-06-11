# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-local-type.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-local-type.cpp`
Purpose: regression for limited-debug-info replacement of a local type created in base vs complete constructors, ensuring retained nodes do not duplicate. Key symbols are template `k<d>`, local type `n` inside `l::l()`, and `C1/C2` constructor DISubprograms. Study note: this is subtle metadata ownership/lifetime handling.
