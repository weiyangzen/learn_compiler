# Research: sources/llvm-project/clang/test/Sema/overloadable-complex.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/overloadable-complex.c`
- Purpose: exercises C `overloadable` resolution with real and complex floating types.
- Key symbols: overloaded `foo`, `promote_or_convert*`.
- Integration/risk/study: highlights that C99 complex-to-complex and scalar promotions interact with overload ranking; two ambiguous-call cases are the key regression points.
