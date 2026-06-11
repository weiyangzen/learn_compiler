# Research: sources/llvm-project/clang/test/Misc/warn-sysheader.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warn-sysheader.cpp`
Matrix test for `-Wsystem-headers` plus `-Werror`/`-Werror=<group>` behavior using a self-including file marked `#pragma clang system_header`. Symbols `f` and `#warning` produce ordinary/custom diagnostics. Risk/study: expected diagnostics vary by macro `A`..`E`, so line stability matters.
