# Research: sources/llvm-project/clang/test/Refactor/LocalRename/BuiltinOffsetof.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/LocalRename/BuiltinOffsetof.cpp`
Purpose: ensures local rename updates identifiers appearing inside `__builtin_offsetof`, including array/field access and macro-expanded `OFFSET_OF_`. Important symbols are fields `field`, `array`, and expected rewritten offsetof expressions. Integration role: refactoring semantic-reference test for nontrivial AST uses. Study note: the subclass case shows inherited field lookup still participates.
