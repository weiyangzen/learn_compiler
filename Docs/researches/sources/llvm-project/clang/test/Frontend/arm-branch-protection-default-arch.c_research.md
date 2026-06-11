# Research: sources/llvm-project/clang/test/Frontend/arm-branch-protection-default-arch.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/arm-branch-protection-default-arch.c`
Purpose: checks ARM default arch rejects all branch-protection target attributes. Symbols/config: `f1`..`f4` with `bti`/`pac-ret` combos; negative IR attribute checks. Deps/integration: target attribute parsing on ARM. Risks/study: all variants should warn uniformly and emit no function attrs.
