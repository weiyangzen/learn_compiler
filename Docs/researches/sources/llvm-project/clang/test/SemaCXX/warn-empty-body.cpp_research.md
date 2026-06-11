# Research: sources/llvm-project/clang/test/SemaCXX/warn-empty-body.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-empty-body.cpp`
Purpose: extensive `-Wempty-body` test covering `if`/`while`/`for`/range-for/`switch`/`do-while`, macro interactions, indentation heuristics, template deduplication, non-warning idioms, and parser recovery. Important symbols are helpers `a/b/c`, macros `MACRO_A`, `AND`, `EMPTY`, `IDENTITY`, and `test1`-`test7`; integration role is warning heuristic quality and fix-it notes. Risks/study notes: many cases distinguish accidental null statements from common idioms or intentionally separate-line semicolons, so formatting sensitivity is part of the contract.
