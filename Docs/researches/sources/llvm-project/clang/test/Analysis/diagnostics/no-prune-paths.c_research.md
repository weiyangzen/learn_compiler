# Research: sources/llvm-project/clang/test/Analysis/diagnostics/no-prune-paths.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/no-prune-paths.c`
Debug-option test for `prune-paths=false`. The only bug is a final null dereference, but with pruning disabled the diagnostic must also retain call/return notes for the helper function.
