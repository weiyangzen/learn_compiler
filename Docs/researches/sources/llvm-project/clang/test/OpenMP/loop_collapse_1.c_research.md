# Research: sources/llvm-project/clang/test/OpenMP/loop_collapse_1.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/loop_collapse_1.c`
- Purpose: front-end diagnostics for `collapse` on imperfectly nested C loops.
- Important symbols/config: errors are triggered when inner-loop increment or condition uses variables (`jb`, `cx`) defined in enclosing loop bodies.
- Integration/risk/study notes: captures a key restriction of collapse analysis: loop control expressions must not depend on body-local state from outer collapsed levels.
