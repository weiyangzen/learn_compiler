# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs1.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs1.h`
Purpose: first external-definition fixture for chained PCH emission tests. Important symbols are tentative globals `x`, `x2`, incomplete arrays, `static int z`, and `struct S s;`. Dependencies/integration: AST file tracking of tentative definitions vs internal linkage vs incomplete objects. Risk/study note: static `z` should stay absent from final IR, which is the main negative check.
