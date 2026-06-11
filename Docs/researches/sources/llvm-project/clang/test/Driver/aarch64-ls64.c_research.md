# Research: sources/llvm-project/clang/test/Driver/aarch64-ls64.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-ls64.c`
Purpose: tests `+ls64` opt-in and default absence, including `+nols64`. Important note is that the accelerator extension is disabled by default even where architecturally available. Risk/study: guards against accidental default enablement.
