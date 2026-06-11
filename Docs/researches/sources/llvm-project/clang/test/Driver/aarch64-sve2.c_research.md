# Research: sources/llvm-project/clang/test/Driver/aarch64-sve2.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-sve2.c`
Purpose: confirms Armv9-A defaults to SVE2 but user `+nosve2` cleanly disables only SVE2 while keeping the rest of the v9 feature set. Risk/study: small but important default-negation test.
