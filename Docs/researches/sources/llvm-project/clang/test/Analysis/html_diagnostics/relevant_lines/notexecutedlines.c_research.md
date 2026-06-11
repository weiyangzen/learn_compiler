# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/notexecutedlines.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/notexecutedlines.c`
- Purpose: path-insensitive relevant-line inclusion.
- Important symbols: `f`, unused/never-executed arithmetic on `zzz`.
- Integration/risk notes: ensures the warning line still appears in `relevant_lines` even if it was not on an executed path.
