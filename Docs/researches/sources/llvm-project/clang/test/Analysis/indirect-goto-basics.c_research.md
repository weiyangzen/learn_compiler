# Research: sources/llvm-project/clang/test/Analysis/indirect-goto-basics.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/indirect-goto-basics.c`
- Purpose: core modeling test for GNU computed `goto`.
- Important symbols: `goto_known_label_*`, `goto_symbolic`, `goto_nullpointer`, `goto_undefined`, helper `select`.
- Integration/risk notes: checks exact dispatch when the label target is known, over-approximation for symbolic targets, and current missing diagnostics for null/undefined indirect-goto targets.
