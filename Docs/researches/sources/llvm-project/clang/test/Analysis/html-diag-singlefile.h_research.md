# Research: sources/llvm-project/clang/test/Analysis/html-diag-singlefile.h

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html-diag-singlefile.h`
- Purpose: header-side bug source for the single-file HTML regression.
- Important symbols: inline `f` with null dereference.
- Integration/risk notes: the warning is intentionally in the header to force cross-file diagnostic behavior.
