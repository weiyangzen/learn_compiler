# Research: sources/llvm-project/clang/test/ASTMerge/class/Inputs/class2.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class/Inputs/class2.cpp`
Companion TU with mismatched `B::y` type, different `foo` return/type signature, extra enum enumerator, and missing friends in `F2`/`F3`. These differences drive ODR warning paths for records, enums, and friend declarations.
