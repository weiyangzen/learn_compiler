# Research: sources/llvm-project/clang/test/Profile/c-mcdc-logicalop-ternary.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-mcdc-logicalop-ternary.c`
Purpose: validates MC/DC instrumentation for a ternary whose true arm contains `&&` and false arm contains `||`. Important symbols are `test`, `@__profbm_test`, and three separate MCDC temporaries/paths (`cond.true`, `land.end`, `cond.false`, `lor.end`). Integration role: exercises path-sensitive bitmap updates across nested expression forms. Risk/study note: the `NOMCDC` checks establish that plain coverage mapping must not emit MC/DC state.
