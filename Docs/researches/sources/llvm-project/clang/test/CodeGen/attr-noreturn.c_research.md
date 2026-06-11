# Research: sources/llvm-project/clang/test/CodeGen/attr-noreturn.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-noreturn.c`
Purpose: checks how `noreturn` affects control flow, especially through function pointers and conditional operators, and contrasts GNU `__attribute__((noreturn))`, `_Noreturn`, and `[[noreturn]]`. Important symbols are `p`, `f`, `t1`..`t4`, and the three `test_conditional_*` functions. Integration is CFG/terminator generation rather than mere attribute printing; risk is semantic because only some conditional-function-pointer expressions are treated as definitely non-returning.
