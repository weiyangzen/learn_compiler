# Research: sources/llvm-project/clang/test/Frontend/arm-invalid-branch-protection.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/arm-invalid-branch-protection.c`
Purpose: validates warning for invalid `b-key` branch-protection component on ARM. Symbols/config: several `-mbranch-protection=` combinations. Deps/integration: option parser. Risks/study: component validation must catch bad tokens inside compound strings.
