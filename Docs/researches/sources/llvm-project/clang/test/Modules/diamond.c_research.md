# Research: sources/llvm-project/clang/test/Modules/diamond.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/diamond.c`
Purpose: same diamond import graph without PCH, via direct `@import diamond_bottom;`. Role: baseline regression for transitive import merging. Risk: identical expected mismatch as the PCH variant.
