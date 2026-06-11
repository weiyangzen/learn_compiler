# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multiline_func_def.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multiline_func_def.c`
- Purpose: relevant-lines extraction for a multiline function signature.
- Important symbols: `f(int coin, int paramA, int paramB)`, null dereference branch.
- Integration/risk notes: checks that relevant-line highlighting includes split signature lines as part of the executed context.
