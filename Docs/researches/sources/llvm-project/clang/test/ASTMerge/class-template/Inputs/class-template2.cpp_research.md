# Research: sources/llvm-project/clang/test/ASTMerge/class-template/Inputs/class-template2.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class-template/Inputs/class-template2.cpp`
Companion TU that intentionally changes parameter kinds/types (`int` vs `long`, typename vs template-template), extern variable instantiations, and a specialization field type (`X0<wchar_t>::member`). This is structured to trigger ODR/import diagnostics at both template signature and specialization-definition layers.
