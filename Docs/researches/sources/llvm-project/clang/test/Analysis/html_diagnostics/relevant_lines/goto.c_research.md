# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/goto.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/goto.c`
- Purpose: relevant-lines extraction test for a path containing `goto`.
- Important symbols: `goto_test`, label `mylabel`, null dereference at return.
- Integration/risk notes: `CHECK` asserts exact per-line relevance map embedded in the HTML report JS.
