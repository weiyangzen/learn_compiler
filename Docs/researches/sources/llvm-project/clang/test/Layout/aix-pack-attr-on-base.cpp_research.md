# Research: sources/llvm-project/clang/test/Layout/aix-pack-attr-on-base.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-pack-attr-on-base.cpp`
Purpose: LLVM IR-level check that `__packed__` on a derived class forces object alignment and size as expected on AIX. Important symbols: bases `A`, `B`, packed derived `C`, globals `c` and `s`. Integration: bridges layout rules to emitted IR alignment. Risk/study: concise ABI-to-IR confirmation.
