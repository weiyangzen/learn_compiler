# Research: sources/llvm-project/clang/test/Layout/aix-power-natural-interaction.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-power-natural-interaction.cpp`
Purpose: checks interaction between `#pragma align(natural)` and normal AIX power alignment across inheritance and member embedding. Important symbols: namespaces `test1`..`test4`, structs `A`, `B`, `C`. Integration: verifies when natural alignment changes preferred alignment of doubles and when surrounding aggregates inherit or suppress it. Risk/study: compare cases where `natural` is on the member type versus the containing type.
