# Research: sources/llvm-project/clang/test/SemaCXX/conversion-incomplete-type.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/conversion-incomplete-type.cpp`
Purpose: verifies that conversion to a forward-declared destination type is rejected cleanly. Both member and static-member call paths pass `string` to a function taking `const StringPiece&`, and Clang must emit “no viable conversion … to incomplete type” plus forward-declaration notes. Integration role is incomplete-type handling during implicit conversion sequence formation.
