# Research: sources/llvm-project/clang/test/Driver/aarch64-mops.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-mops.c`
Purpose: tests `+mops` enablement where FEAT_MOPS is optional or implied on later architectures. Important outputs are IR `target-features` with `+mops` or `-mops`. Risk/study: standard extension availability guard.
