# Research: sources/llvm-project/clang/test/Tooling/pch.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/pch.cpp`
Purpose: tooling regression for stat-cache lifetime when loading a PCH and then processing another translation unit with an unrelated include. It builds a PCH from `Inputs/pch.h`, runs `clang-check -ast-dump`, and checks output is non-empty. Risks/study: file-manager/cache state across multiple TUs.
