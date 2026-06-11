# Research: sources/llvm-project/clang/test/Driver/aarch64-oryon-1.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-oryon-1.c`
Purpose: CPU/tune test for Qualcomm `oryon-1`, notable because `-mcpu` also implies `+v8.6a` and still obeys `-mcpu` over `-mtune`. Risk/study: combines CPU aliasing with architecture-feature implication.
