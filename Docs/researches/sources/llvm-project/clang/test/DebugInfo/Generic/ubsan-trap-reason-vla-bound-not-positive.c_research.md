# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-vla-bound-not-positive.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-vla-bound-not-positive.c`
Purpose: validates VLA bound violations trap with reason `24` and corresponding message metadata. Important symbols are global `n` and `vla_bound_not_positive`. Integration is VLA sanitizer lowering plus debug annotation; risk is low.
