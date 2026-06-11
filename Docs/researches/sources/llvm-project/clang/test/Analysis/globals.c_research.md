# Research: sources/llvm-project/clang/test/Analysis/globals.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/globals.c`
- Purpose: extent modeling for arrays with redeclarations.
- Important symbols: `extern_redecl`, `tentative_redecl`, `direct_decl`, `clang_analyzer_getExtent`.
- Integration/risk notes: verifies final array extents resolve correctly regardless of declaration style.
