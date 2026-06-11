# Research: sources/llvm-project/clang/test/CoverageMapping/comment-in-macro.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/comment-in-macro.c`
- Purpose: Ensures comments attached to macro definitions do not corrupt expansion regions.
- Important symbols/config: macros `x1`, `x2`; `main()` expands both; checks separate synthetic files for macro bodies.
- Dependencies/integration/risk: Source-location robustness around comments inside macro definitions.
