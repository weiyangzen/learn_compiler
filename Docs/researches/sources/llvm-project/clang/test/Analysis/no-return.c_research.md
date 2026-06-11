# Research: sources/llvm-project/clang/test/Analysis/no-return.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/no-return.c`
Purpose: validates consistent handling of `[[noreturn]]` direct calls and function-pointer calls. Important symbols are `fatal_fun`, `fatal_fptr`, `fatal_decl`, and `caller`; integration role is preventing infeasible “function returns nonzero” paths that would otherwise produce bogus divide-by-zero diagnostics.
