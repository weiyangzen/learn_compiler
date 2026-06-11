# Research: sources/llvm-project/clang/test/Sema/attr-noreturn.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-noreturn.c`
Purpose: broad C coverage for `noreturn`, including K&R declarations, bad subjects, bad arguments, diagnostics promoted to error, pointer/function-pointer placements, and control-flow warnings on returning definitions. Important symbols are `f0`–`f10`, `fp`, `fps`, `ifps`; integration role is CFG/control-flow validation and attributed function-type propagation.
