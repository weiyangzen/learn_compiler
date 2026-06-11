# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyout-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyout-clause.c`
Purpose: validates compute `copyout` in C, including deprecated aliases and `zero` modifier support. Important symbols are `uses` and `ModList`; checks cover legal varlists, invalid casts/expressions, invalid modifier names, loop rejection, and the fact that `alwaysin`/`readonly` are forbidden while `alwaysout`/`zero`/`capture` are allowed. Integration role: defines `copyout`’s semantic contract apart from generic varlist parsing. Risk: modifier-policy bugs will show here before AST-level tests do.
