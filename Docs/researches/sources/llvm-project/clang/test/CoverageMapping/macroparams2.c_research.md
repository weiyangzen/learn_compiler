# Research: sources/llvm-project/clang/test/CoverageMapping/macroparams2.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/macroparams2.c`
- Purpose: Tests macro parameters that are member-access expressions inside a condition.
- Important symbols/config: `MACRO(REFS, CALLS)`, `struct S`, `if (MACRO(arr[n].j, arr[n].i))`.
- Dependencies/integration/risk: Ensures compound member expressions survive macro expansion with accurate coverage spans.
