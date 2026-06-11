# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs2.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs2.h`
Purpose: second external-definition fixture layered on the first. Important symbols are tentative `y`, `y2`, another `static z`, and incomplete arrays including `incomplete_array3`. Dependencies/integration: chained-PCH external definition coalescing. Risk/study note: duplicates and incompletes are deliberate to catch double-emission bugs.
