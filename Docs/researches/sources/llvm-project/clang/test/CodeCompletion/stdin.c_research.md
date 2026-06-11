# Research: sources/llvm-project/clang/test/CodeCompletion/stdin.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/stdin.c`
Purpose: verifies code completion works when source comes from stdin (`-`). Important configuration is `-code-completion-at=-:4:6` and expected enum-tag suggestions `X` and `Y`; dependency is cc1 stdin path handling; risk is path/source-location plumbing drift.
