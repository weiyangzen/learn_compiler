# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-scalar-ids.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-scalar-ids.cpp`
- Purpose: Checks MC/DC branch/decision IDs for scalar logical expressions assigned into locals.
- Important symbols/config: `func_scalar_and`, `func_scalar_or`, `func_scalar_mix`; `bar(...)` consumes computed booleans so all expressions are materialized.
- Dependencies/integration/risk: Focuses on deterministic ID/counter layout for expression statements, not control-flow statements.
