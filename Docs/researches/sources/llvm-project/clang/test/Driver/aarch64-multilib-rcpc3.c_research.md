# Research: sources/llvm-project/clang/test/Driver/aarch64-multilib-rcpc3.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-multilib-rcpc3.c`
Purpose: ensures multilib flag synthesis from `-march=...+rcpc3` does not produce empty anonymous extensions resulting in `++`. Important check is presence of `+rcpc+rcpc3+` without duplicate plus signs. Risk/study: subtle regression in option-to-multilib-flag canonicalization.
