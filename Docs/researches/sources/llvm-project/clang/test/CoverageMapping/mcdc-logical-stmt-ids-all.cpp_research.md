# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-stmt-ids-all.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-stmt-ids-all.cpp`
- Purpose: Broad MC/DC suite for logical expressions in `if`, `while`, `for`, `do`, and ternary contexts, including nested mixed expressions.
- Important symbols/config: many `func_*` variants over 2–6 conditions with nested `&&`/`||` groups; checks decision metadata and branch vectors.
- Dependencies/integration/risk: This is the statement-context companion to the scalar-ID test. Study note: it is useful for comparing how the same logical form is instrumented differently depending on statement context.
