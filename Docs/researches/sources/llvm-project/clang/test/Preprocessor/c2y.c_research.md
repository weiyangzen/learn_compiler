# Research: sources/llvm-project/clang/test/Preprocessor/c2y.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/c2y.c`
Purpose: temporary check for future-C mode macro monotonicity. Important symbols/configuration: `static_assert(__STDC_VERSION__ > 202311L)` under `-std=c2y`. Dependencies: current experimental standard mode. Integration role: avoids accidentally reusing the C23 version value in next-draft mode. Risks: intentionally loose until WG14 assigns a final number. Study notes: marked FIXME for eventual exact-value assertion.
