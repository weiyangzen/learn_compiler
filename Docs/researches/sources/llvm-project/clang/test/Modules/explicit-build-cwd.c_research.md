# Research: sources/llvm-project/clang/test/Modules/explicit-build-cwd.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-cwd.c`
Purpose: confirms explicitly building the same module from different working directories yields byte-identical PCM output. Role: PCM reproducibility regression. Risk: absolute-path leakage would fail the diff.
