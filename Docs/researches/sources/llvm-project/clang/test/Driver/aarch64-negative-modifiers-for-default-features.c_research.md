# Research: sources/llvm-project/clang/test/Driver/aarch64-negative-modifiers-for-default-features.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-negative-modifiers-for-default-features.c`
Purpose: checks negative modifiers can disable features that would otherwise be default for Armv8.5-A, specifically `flagm`, `sb`, and `ssbs`. Risk/study: important for ensuring explicit user disable flags override architecture defaults cleanly.
