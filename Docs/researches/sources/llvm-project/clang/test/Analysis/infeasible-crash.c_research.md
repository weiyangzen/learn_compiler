# Research: sources/llvm-project/clang/test/Analysis/infeasible-crash.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/infeasible-crash.c`
- Purpose: no-crash regression when branching from an already infeasible state.
- Important symbols: struct `b`, global `c`, `invalidate`, arithmetic on `f`/`g`, `memmove`.
- Integration/risk notes: comments document the contradictory parent constraints; `memmove` previously crashed because both true/false states were null.
