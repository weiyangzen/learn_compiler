# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/invalid.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/invalid.c`
Purpose: negative test ensuring an invalid `main` signature produces compile errors and does not crash the analyzer. The RUN line still enables taint and ArrayBound to verify robustness under malformed entrypoint declarations. Integration role: protects main-parameter special-casing from assuming well-formed signatures. Risk is analyzer-side crash during startup-parameter inspection.
