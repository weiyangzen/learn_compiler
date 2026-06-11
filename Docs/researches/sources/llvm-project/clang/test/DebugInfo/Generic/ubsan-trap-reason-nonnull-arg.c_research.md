# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-arg.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-arg.c`
Purpose: validates `nonnull` attribute argument violations trap with reason `16`. Important symbols are `nonnull_arg` and `trigger_nonnull_arg`. Integration is attribute-based argument checking plus debug annotation; risk is message wording.
